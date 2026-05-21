# Compress Validation

The compress step turns a captured `.lds` (raw 10-bit RF samples) into a `.ldf` (FLAC-compressed master), typically reducing storage by 30-50% with no quality loss. The compressed `.ldf` is intended as your *replacement* for the `.lds` — i.e. once you trust the `.ldf`, the `.lds` can be deleted.

That's the whole point of the compress step, **but it also makes silent compress failures genuinely dangerous**: if the compress reports "completed" but actually wrote a truncated file, deleting the `.lds` would lose your master forever.

This page explains the three-tier validation system the toolkit uses to make that path safe.

## The problem

The `ld-compress` tool (which wraps `ffmpeg` or `flaldf` depending on CPU/GPU mode) has been observed to exit with status code `0` even when it stopped writing partway through the source. The Workflow Control Centre's progress display jumps from e.g. "27 min remaining" straight to "completed" in an instant, but the resulting `.ldf` only contains a fraction of the source content.

The toolkit's original validation criteria were:

1. `ld-compress` exited cleanly (return code 0)
2. The `.ldf` file exists on disk
3. The `.ldf` file is non-empty

All three pass for a silently-truncated file. So the toolkit applies three additional layers of validation, each with different cost / coverage trade-offs.

## Tier 1: Structural seek check (always on, ~1 second)

**What it does.** After `ld-compress` reports completion, the toolkit uses `ld-ldf-reader` to *seek* the `.ldf` to a sample position 1 million samples before the expected end of the file (computed from `source_lds_size × 4/5`, since `.lds` packs 4 samples per 5 bytes). It then tries to read 1 MB of decoded samples back.

- If 1 MB reads back successfully, the file extends to at least the expected length and the compress wrote everything → job marked **completed**.
- If the seek returns less than 500 KB, the file is shorter than expected → job marked **failed** with an explicit *"DO NOT DELETE THE SOURCE .lds"* warning in the error message.

**Performance.** ~1 second regardless of file size. FLAC's frame-level seeking is O(log n).

**Catches.** Gross truncation (the dominant failure mode of a silently-failing compress).

**Misses.** Mid-stream FLAC frame corruption that doesn't shorten the file. That's what Tier 2 is for.

**Status.** Always on. Cannot be disabled — the cost is negligible and the protection is the most important.

## Tier 2: FLAC integrity check (on by default, toggleable)

**What it does.** Streams the entire `.ldf` through `ld-ldf-reader` to `/dev/null` and checks the exit code. Every FLAC frame's CRC is verified end-to-end during the decode. If any frame fails its CRC, `ld-ldf-reader` exits non-zero and the toolkit marks the job failed.

**Performance.** Slow — measured at ~17 minutes per hour of capture on a modern CPU (so ~45 minutes for a 2.5 hour tape). Roughly real-time-of-tape divided by 3.

**Catches.** Mid-file corruption (single bit flips, partial overwrites, incomplete frames) in addition to gross truncation.

**Misses.** Nothing within the FLAC stream's CRC coverage — but does *not* compare sample counts against the source. That's what Tier 3 is for.

**Status.** Enabled per project via the `flac_integrity_check` flag in **COMPRESS FLAGS** (X menu → page 4). Defaults to **on** because losing your source `.lds` to a silently-bad `.ldf` is much worse than the 45 minutes of integrity checking. Disable per project only if you're comfortable trusting Tier 1 alone (e.g. for fast iteration on short captures).

**How to toggle:**

```
1X          # Open flags for project 1
            # Navigate to "COMPRESS FLAGS" page (page 4)
            # Select "FLAC integrity check after compress"
            # Press Enter to toggle off
```

## Tier 3: Full sample-count validation (manual, definitive)

**What it does.** Streams the entire `.ldf` through `ld-ldf-reader`, counts decoded bytes, and compares the count to the expected value computed from the source `.lds` size (`bytes × 4/5 × 2` for 16-bit decoded output). If the actual count matches expected to within ~1 MB (allowance for FLAC frame boundary alignment), the `.ldf` is confirmed bit-for-bit complete.

**Performance.** Slow — ~45 minutes for a 2.5 hour tape. Same cost as Tier 2 since both require a full decode pass; Tier 3 additionally counts bytes for an exact comparison.

**Catches.** Everything Tier 1 and Tier 2 catch, plus subtle off-by-N sample-count discrepancies that pass the FLAC CRC but indicate a corrupt master.

**Misses.** Nothing structural. Does not validate that the actual *content* is meaningful (a `.ldf` of noise would pass — but `ld-compress` would never produce one).

**Status.** User-initiated only. Run before any irreversible action (e.g. deleting the source `.lds` after the compress).

**How to run:**

In the Workflow Control Centre, type:

```
1mv         # Project 1, compress, validate
2mv         # Project 2, compress, validate
```

The command name parses as "project N, **m**(compress), **v**(alidate)" — same grammar as the existing coordinate commands (`1D`, `1E`, etc.).

The validation runs in a background thread so the WCC stays responsive. Result appears in the status bar:

- **Pass** — e.g. *"✓ Validate PASS for Tape.ldf: decoded 725,031,579,648 bytes (expected 725,031,583,744, 100.0000%) in 2578s. Safe to delete .lds."*
- **Fail** — e.g. *"✗ Validate FAIL for Tape.ldf: decoded 350,000,000,000 bytes, expected 725,031,583,744 (48.27%). DO NOT DELETE .lds."*

If the source `.lds` has already been deleted, Tier 3 falls back to running the Tier 2 integrity check on the `.ldf` alone (since it can't compare sample counts without the source).

## Recommended workflow

For a typical capture, this is the pattern that produces the safest masters with the least time wasted:

1. **Compress** the `.lds` to `.ldf` via the normal workflow (`1M` etc.). Tier 1 runs automatically (~1 second).
2. **Tier 2 runs automatically** if `flac_integrity_check` is on (the default). Wait for it to finish before moving on; ~45 minutes for a 2.5 hour tape.
3. **Before deleting the source `.lds`**, optionally run **Tier 3** via `1mv` for absolute certainty. This re-runs a similar pass to Tier 2 but with explicit byte counting. Use this on irreplaceable masters; skip it for everyday captures where Tier 1 + Tier 2 is sufficient.
4. **Once Tier 3 reports PASS**, the `.lds` can be deleted.

## Why Tier 2 isn't simply "always on, can't disable"

Some users have one of:

- Very long captures where 45+ minutes of post-compress check is a significant fraction of the workflow time
- Confidence in their hardware that Tier 1 is sufficient
- A separate verification workflow (e.g. periodically running Tier 3 manually) and don't need the automatic version

For those cases, disabling `flac_integrity_check` per project is reasonable. The default of **on** matches the conservative position that data safety beats workflow speed.

## Why Tier 3 isn't automatic

Tier 3 is essentially the same work as Tier 2 but with one extra step (byte counting). Having both run automatically would double the post-compress time for marginal additional safety in normal operation. Tier 3 exists as a user-initiated command for the specific case of "I'm about to delete the source — confirm one more time."

## What if validation finds a bad `.ldf`?

The job is marked **failed** with an explicit error message and the source `.lds` is preserved. The recommended response:

1. Don't delete the source `.lds`.
2. Move or rename the bad `.ldf` so it doesn't get mistaken for a good one.
3. Investigate root cause: disk I/O errors (`dmesg`), out-of-memory conditions during compress, `ld-compress` bugs.
4. Re-run the compress with the same source `.lds`. If the failure was transient (memory pressure, scheduler hiccup), the retry will likely succeed.
5. If the failure is repeatable on the same source, file an issue with the `ld-compress` project. The source `.lds` is still available as the master.

## Related

- [[Project Flags]] — full guide to the X menu including COMPRESS FLAGS
- [[Workflow Control Centre]] — the WCC interface where validation commands run
- [[Pipeline Overview]] — where compress sits in the overall workflow
