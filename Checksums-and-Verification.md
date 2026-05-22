# Checksums and Verification

The toolkit can automatically fingerprint every capture and processed output with a SHA-256 hash, store these in a per-project log, and surface tamper / corruption detection in the Workflow Control Centre. This page explains when hashes are created, what the WCC's new status states mean, and how to verify files later.

See also [[Compress Validation]] for the three-tier compress validation system; checksums are an additional safety layer that work alongside it.

## Why hash every file?

The toolkit's job is to convert irreplaceable analogue tape captures into long-lived digital archives. Every file produced — the raw `.lds`, the FLAC audio, the compressed `.ldf` master, the final `.mkv` — represents real source material that can never be exactly re-created if lost or corrupted.

A SHA-256 hash recorded at the time of creation gives you a permanent fingerprint that lets you later answer two questions:

- **"Has this file been modified since I trusted it?"** — quickly answered by comparing file size and mtime to the recorded values (no re-hashing needed)
- **"Is this file still bit-for-bit what I believed it to be?"** — answered by re-hashing and comparing (slow but definitive)

## When hashes get created

### After capture (the 3 originals)

When a capture completes (DdD + sox both confirmed exited, files flushed to disk), the capture flow shows a **5-second cancel window**:

```
Capture complete — 3 file(s), total 422.1 GB ready for hash.

Starting hash compute in 5… (press any key to cancel)
```

If you don't press a key, the toolkit hashes the three originals (`.lds`, `.flac`, `.json`) sequentially with a progress bar, and writes the result to `<project>_validation.log`. If you press any key during the countdown, hashing is skipped (a `CANCELLED` entry is still logged so you have a record of the skip).

This is the **only** inline hashing the toolkit does. Everything else flows through the background job queue.

### After each validated step (compress / align / export / final-mux)

Each pipeline step has its own validation. When a step's validation passes (e.g. the compress step's Tier 1 + Tier 2 checks), the toolkit automatically enqueues a `checksum` job to hash that step's output. The job runs in the background; the WCC matrix shows `HASHING` (flashing) in the relevant column while it runs, and `VALIDATED` (green) when it completes.

Hashes for derived outputs are only created **after the validation has passed**, ensuring you never record a hash for a known-bad file. If validation fails, the step is marked `FAILED` and no hash is recorded.

### Retrospectively (existing projects)

For projects that were captured/processed before the auto-checksum feature existed, the WCC has two commands:

- **`hash N`** — for project N, hash any tracked files that don't yet have a recorded hash. Skips files that are already validated; appends new entries to the log.
- **`verify N`** — re-hash all of project N's tracked files and compare to recorded hashes. Records `PASS` or `INVALID` entries depending on whether the hashes still match.

Both queue background jobs and surface results in the WCC matrix.

## What the WCC matrix shows

For each project step (capture, decode, compress, export, align, final), the WCC matrix shows one of the following states:

| State | When | Display |
|---|---|---|
| `Ready` | Prerequisites met, can run | white |
| `Queued` | Waiting in job queue | dim |
| `Processing` | Step actively running | blue |
| `Failed` | Last attempt failed | red |
| `Complete` | File exists, no hash recorded | green |
| **`Hashing…`** | Checksum job actively running for this step's outputs | bright cyan, **flashing 1 Hz** |
| **`Validated`** | Hash recorded, file's size+mtime still match what was recorded | bright green |
| **`Stale`** | Hash recorded, but file's size or mtime has changed | yellow |
| **`INVALID`** | Explicit verify revealed a hash mismatch | bold red |

`Stale` means *something has changed since the hash was recorded* — could be benign (you legitimately replaced the file and need to re-hash) or a warning sign (unexpected modification). Use `verify N` to re-hash and confirm.

`INVALID` means a `verify` operation already found a mismatch — treat this as an alert that the file may be corrupt.

### The cheap-check trick

The WCC determines `VALIDATED` vs `STALE` **without re-hashing the file**. When a hash is recorded, the file's size and mtime are recorded alongside it. The matrix status check is just:

1. Read the project's validation log (small text file)
2. `stat()` each tracked file (microseconds)
3. If size+mtime match the recorded values → `VALIDATED`
4. If they don't → `STALE`

This is fast enough to run on every WCC refresh (4 Hz). Real hash verification happens only when you explicitly run `verify N`.

## The validation log

Every project has a single `<basename>_validation.log` file alongside its captures. It's an append-only plain text log — each event (capture-time hash, post-step hash, verify pass/fail, full Tier 3 validation) adds a section.

Example excerpt:

```
[2026-05-22T13:42:55] Capture: post-capture hash of originals  →  DONE
  total elapsed:  91s

  File identity + checksums (SHA-256):
    .lds       453,144,739,840 bytes  mtime 2026-05-21T13:27:31  abc123...  (87s)
          /mnt/.../Australia Trip.lds
    .flac        2,572,924,105 bytes  mtime 2026-05-21T13:27:31  def456...  (4s)
          /mnt/.../Australia Trip.flac
    .json                  689 bytes  mtime 2026-05-21T13:27:31  789abc...  (0s)
          /mnt/.../Australia Trip.json

[2026-05-22T16:51:30] Compress: hash recorded  →  DONE
  total elapsed:  87s

  File identity + checksums (SHA-256):
    .ldf       290,430,751,776 bytes  mtime 2026-05-22T16:51:30  a1b2c3...  (87s)
          /mnt/.../Australia Trip.ldf

[2026-05-23T09:00:00] Verify: re-hash + compare to log  →  PASS — all hashes match prior record
  total elapsed:  178s

    .lds      MATCH    abc123...
    .flac     MATCH    def456...
    .json     MATCH    789abc...
    .ldf      MATCH    a1b2c3...
```

## Manual commands reference

| Command | What it does |
|---|---|
| `hash 1` | Queue checksum job(s) for any of project 1's files lacking a hash. Skips files already validated. |
| `verify 1` | Re-hash all of project 1's tracked files and compare to recorded hashes. Logs PASS or INVALID. |
| `1mv` | Tier 3 full validation: decode the entire `.ldf`, count samples, compare to expected from `.lds` size. Records full checksums of all 3 originals + the `.ldf`. |

`1mv` is the most thorough check; `verify N` is faster (just hash compare); `hash N` is a one-time fill-in for existing data.

## Configuration

A global toggle controls automatic hashing:

```
Main menu → 2 (VHS-Decode) → 3 (Performance Settings) → 5 (Toggle Auto-checksum)
```

Default: **on**. When off, no automatic hashing happens — you can still manually hash via `hash N` / `verify N` at any time.

The setting lives in `config/config.json` under `performance_settings.auto_checksum`.

## Hashing costs

Approximate sequential-read times on NVMe storage (typical capture target):

| File | Size | Hash time |
|---|---|---|
| `.lds` (2.5 h tape) | ~400 GB | ~2 minutes |
| `.ldf` (compressed master) | ~270 GB | ~90 seconds |
| `.flac` (source audio) | ~2.5 GB | ~5 seconds |
| `.json` (DdD metadata) | ~700 bytes | instant |
| `_aligned.flac` | similar to source FLAC | ~5 seconds |
| `_ffv1.mkv` (decoded video) | ~140 GB | ~50 seconds |
| `_final.mkv` (muxed output) | ~140 GB | ~50 seconds |

On spinning HDD storage these times are 5–10× longer. If you're capturing to slow storage and the post-capture hash window bothers you, set `auto_checksum` to off and run `hash N` manually when convenient.

## Practical workflow

1. **Capture** → 5 s cancel window → 3 originals hashed automatically (or skipped if cancelled).
2. **Compress** → after Tier 2 validation passes → `.ldf` hashed automatically. Matrix shows `Hashing…` → `Validated`.
3. **Decode / Export / Align / Final-mux** → each step's outputs hashed after success. Same `Hashing…` → `Validated` flow.
4. **Before deleting the source `.lds`** → run `1mv` for the definitive full validation; the log records all checksums together as the "I trust this master" snapshot.
5. **Periodic re-check** (optional, e.g. before migration / once a year) → run `verify N` to confirm nothing has changed.

If `verify N` ever reports `INVALID`, the validation log records exactly which file mismatched. Don't delete anything until you've understood why.

## Related

- [[Compress Validation]] — three-tier compress validation (Tier 1 seek check, Tier 2 FLAC integrity, Tier 3 full decode)
- [[Workflow Control Centre]] — the WCC interface where checksum commands run
- [[Pipeline Overview]] — overall pipeline workflow
