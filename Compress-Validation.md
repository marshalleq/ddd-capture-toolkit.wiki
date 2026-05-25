# Compress Validation

The compress step turns a captured `.lds` (raw 10-bit RF samples) into a `.ldf` (FLAC-compressed master), reducing storage by 30–50% with no quality loss. The `.ldf` is intended as your *replacement* for the `.lds` — once you trust it, the `.lds` can be deleted.

The compress validation system layers three independent checks over that step so a silently-incomplete `.ldf` can't be mistaken for a good one. Tier 1 is mandatory and runs automatically; Tier 2 is on by default and toggleable per project; Tier 3 is user-initiated for the moment you're about to delete the source `.lds`.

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

**Status.** Enabled per project via the `flac_integrity_check` flag in **COMPRESS FLAGS** (X menu → page 4). Defaults to **on**.

**When to disable.** Long captures where 45+ minutes of post-compress check is a meaningful fraction of the workflow time, fast iteration on short test captures, or workflows that run Tier 3 separately on a schedule. Leave it on for archival masters.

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

**Status.** User-initiated by default, or auto-runs after every compress when the per-project `auto_tier3_validate` flag is on (see [Auto Tier 3 after compress](#auto-tier-3-after-compress) below). Run before any irreversible action (e.g. deleting the source `.lds` after the compress).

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

On PASS, the toolkit writes a `<basename>.ldf.validated` sidecar next to the `.ldf`. The sidecar records the lds/ldf sizes, mtimes, SHA-256 hashes, decoded-vs-expected byte counts, tolerance, and the elapsed time of the validation — enough that a future reader can re-derive the verdict from the data, not just trust a token. Presence of this sidecar is the gate the `stage N` archive command checks before moving intermediates aside.

If the source `.lds` has already been deleted, Tier 3 falls back to running the Tier 2 integrity check on the `.ldf` alone (since it can't compare sample counts without the source). No `.ldf.validated` sidecar is written in that case, since the gate requires an actual lds-vs-ldf comparison.

## Auto Tier 3 after compress

For batch archival — the headline use case of this toolkit — the **Auto Tier 3 validate** setting (system default **ON**) makes the `.lds` safely deletable as soon as compress finishes, with no manual `1mv` step.

When this is on (system-wide or per-project), the toolkit:

1. Runs the compress (`1M`) and Tier 1 as normal.
2. **Skips Tier 2.** Tier 3 is a strict superset of Tier 2 — same decode pass, plus the sample-count comparison — so running both back-to-back wastes ~45 min per capture.
3. **Automatically enqueues a `compress-validate-tier3` job** for the `.ldf` against the source `.lds`.
4. On PASS, writes the `.ldf.validated` sidecar — the `.lds` is now safely deletable.

Combined timeline for a 2.5 h tape:

| Mode | Compress | Tier 2 (auto) | Manual `1mv` | Tier 3 (auto) | Total time to "delete .lds safely" |
|---|---|---|---|---|---|
| Default (Auto Tier 3 **on**) | ~45 min | — (skipped) | — | ~45 min | **~90 min, fully unattended** |
| Auto Tier 3 off + manual `1mv` | ~45 min | ~45 min | ~45 min | — | ~135 min, one click required |
| Auto Tier 3 off, no `1mv` | ~45 min | ~45 min | — | — | Tier 2 PASS only — no `.ldf.validated` sidecar; manual `1mv` still required |

### Where to set it

- **Global default** — VHS-Decode menu → Performance Settings → "Toggle Auto Tier 3 validate". Lives in `config/config.json` under `performance_settings.auto_tier3_validate`. System default is **on**; turn off if you specifically want Tier 2 to be the post-compress check for everything.
- **Per-project override** — WCC: `1X` → COMPRESS FLAGS → "Auto Tier 3 validate". When unset (the default), the project inherits the global. When set explicitly (on or off), the project overrides the global. Useful for one-off captures where the `.lds` won't be retained at all.

### What happens if the `.lds` isn't on disk

Tier 3 needs the source `.lds` to compute the expected sample count. If the `.lds` is missing when compress finishes (e.g. you moved it to slow storage before compress completed, or it was already on a removable disk), the toolkit:

- **Records a loud warning** in the project's `_validation.log`: a `Tier 3 (auto): SKIPPED — …` entry that names the missing file and states clearly that **no `.ldf.validated` sidecar will be written**.
- **Logs a warning** to the job logger so it's visible in any monitoring you have set up.
- **Does not run Tier 2 in its place.** Substituting a lesser check (Tier 2 PASS does not get you `.lds`-deletable) would mask the fact that your requested validation didn't happen. The absence of the `.ldf.validated` sidecar is the deliberate signal that the gate didn't fire.

Recovery: put the `.lds` back where it was and run `1mv` manually, or accept the `.ldf` as Tier-1-only and decide based on downstream pipeline use.

## Recommended workflow

For a typical capture, this is the pattern that produces the safest masters with the least time wasted:

1. **Compress** the `.lds` to `.ldf` via the normal workflow (`1M` etc.). Tier 1 runs automatically (~1 second).
2. **Tier 2 runs automatically** if `flac_integrity_check` is on (the default) — *unless* `auto_tier3_validate` is also on, in which case Tier 2 is skipped because Tier 3 is a strict superset. Wait for the auto-validation to finish; ~45 minutes for a 2.5 hour tape.
3. **For irreplaceable masters**: enable `auto_tier3_validate` so Tier 3 runs automatically, OR run **Tier 3** manually via `1mv` after compress. This adds the byte-count comparison against the source `.lds`. The auto-flag is the easier path for batch archival; manual `1mv` is fine for one-offs.
4. **Once Tier 3 reports PASS** (and the `.ldf.validated` sidecar exists next to the `.ldf`), the `.lds` can be deleted. The `stage N` archive command will refuse to move intermediates without that sidecar.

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
