# Checksums and Verification

The toolkit automatically fingerprints every capture and processed output with a SHA-256 hash, stores these in a per-project log, and writes a portable `<file>.sha256` sidecar next to each hashed file. The Workflow Control Centre surfaces tamper / corruption detection on every refresh.

See also [[Compress Validation]] for the three-tier compress validation system; checksums are an additional safety layer that works alongside it.

## Why hash every file?

The toolkit's job is to convert irreplaceable analogue tape captures into long-lived digital archives. Every file produced — the raw `.lds`, the FLAC audio, the compressed `.ldf` master, the final `.mkv` — represents real source material that can never be exactly re-created if lost or corrupted.

A SHA-256 hash recorded at the time of creation gives you a permanent fingerprint that lets you later answer two questions:

- **"Has this file been modified since I trusted it?"** — quickly answered by comparing file size and mtime to the recorded values (no re-hashing needed)
- **"Is this file still bit-for-bit what I believed it to be?"** — answered by re-hashing and comparing (slow but definitive)

## Two complementary records

Every hash event produces **two** records:

1. **`<basename>_validation.log`** — one per project, append-only plain text. The authoritative history: every hash, every check, every Tier 1/2/3 validation, with size + mtime + SHA-256 for each file.
2. **`<file>.sha256` sidecar** — one per hashed file, in standard `sha256sum -c` format. A portable snapshot anyone can verify without the toolkit:

   ```bash
   sha256sum -c "My Tape.ldf.sha256"   # Linux
   shasum -a 256 -c "My Tape.ldf.sha256"  # macOS
   Get-FileHash -Algorithm SHA256 "My Tape.ldf"  # Windows (manual compare)
   ```

   The sidecars are refreshed every time a hash is recorded or confirmed, so they always reflect the latest known-good state.

## When hashes get created

### After capture (the 3 originals)

When a capture completes (DdD + sox both confirmed exited, files flushed to disk), the capture flow shows a **5-second cancel window**:

```
Capture complete — 3 file(s), total 422.1 GB ready for hash.

Starting hash compute in 5… (press any key to cancel)
```

If you don't press a key, the toolkit hashes the three originals (`.lds`, `.flac`, `.json`) sequentially with a progress bar, writes the result to `<project>_validation.log`, and drops a `<file>.sha256` next to each. If you press any key during the countdown, hashing is skipped (a `CANCELLED` entry is still logged so you have a record of the skip).

This is the **only** inline hashing the toolkit does. Everything else flows through the background job queue.

### After each validated step (compress / align / export / final-mux)

Each pipeline step has its own validation. When a step's validation passes (e.g. the compress step's Tier 1 + Tier 2 checks), the toolkit automatically enqueues a `checksum` job to hash that step's output. The job runs in the background; the WCC matrix shows `HASHING` (flashing) in the relevant column while it runs, and `Validated` (green) when it completes. The portable `.sha256` sidecar is written alongside the log entry.

Hashes for derived outputs are only created **after the validation has passed**, ensuring you never record a hash for a known-bad file. If validation fails, the step is marked `Failed` and no hash is recorded.

### Retrospectively (existing projects)

For projects captured/processed before the auto-checksum feature existed, the WCC has two commands:

- **`hash N`** — for project N, hash any tracked files that don't yet have a recorded hash. Skips files that already have one; appends new entries to the log and writes their `.sha256` sidecars.
- **`check N`** — re-hash project N's `Touched` / `Changed` / `INVALID` files and compare to recorded hashes. Files already in `Validated` state are skipped, since the cheap size + mtime check has already confirmed they haven't been disturbed and re-hashing them would waste minutes-to-hours of I/O on a big project. On match the recorded identity is refreshed (so `Touched` self-heals to `Validated`); on mismatch the matrix flips to `INVALID`. (`verify N` is accepted as a backwards-compatible alias.)
- **`check N --all`** — same as `check N` but forces a full re-hash of every tracked file regardless of state. Use for an annual archive integrity sweep or before a big move.

Both queue background jobs and surface results in the WCC matrix.

## What the WCC matrix shows

For each project step (capture, decode, compress, export, align, final), the WCC matrix shows one of the following states:

| State | When | Display |
|---|---|---|
| `Ready` | Prerequisites met, can run | white |
| `Queued` | Waiting in job queue | dim |
| `Processing` | Step actively running | blue |
| `Failed` | Last attempt failed | red |
| `Complete` | File exists, no hash recorded (non-COMPRESS columns). For the COMPRESS column this state is never displayed — see `Needs 1mv` below. | green |
| **`Hashing…`** | Checksum job actively running for this step's outputs | bright cyan, **flashing 1 Hz** |
| **`Needs 1mv`** | **COMPRESS column only.** The `.ldf` exists but the `.ldf.validated` sidecar does not — Tier 3 has not passed, the `.lds` is NOT yet safe to delete. The label tells you the exact command to run. (Auto Tier 3 validate is on by default; manual `1mv` is only needed when the auto-mode didn't run — typically because the `.lds` was missing at compress time, or for projects compressed before the auto-mode existed.) | green |
| **`Validated`** | **COMPRESS column:** the `.ldf.validated` sidecar exists AND the hash is current — Tier 3 has passed, the `.lds` is safe to delete. **Other columns:** the file's recorded hash still matches what's on disk (there's no Tier-3 gate for non-COMPRESS steps). | bright green |
| **`Touched`** | Size still matches; **mtime differs**. Content almost certainly fine — common after a copy roundtrip that didn't preserve mtime (Finder, SMB, `rsync` without `-t`). Run `check N` to confirm and self-heal. | yellow |
| **`Changed`** | **Size differs** from the recorded value. Content has definitely changed — investigate before doing anything else. | orange |
| **`INVALID`** | A `check` run already re-hashed the file and the hash did not match. Treat as a corruption alert. | bold red |

### The COMPRESS column tells you exactly what to do

The `.lds`-deletion decision rides on **one fact**: does the `.ldf.validated` sidecar exist next to the `.ldf`? That sidecar is written only by a Tier 3 PASS (the byte-count round-trip against the source `.lds`). Without it, the `.lds` is not safe to delete — regardless of any other hash record that may exist.

The COMPRESS column reflects this directly:

| Cell label | What it means | Action |
|---|---|---|
| `Validated` (bright green) | `.ldf.validated` sidecar present and hash current | `.lds` is safe to delete (or `stage N`, then `rm -rf <project>.intermediate/`) |
| `Needs 1mv` (green) | `.ldf.validated` sidecar **missing** | Run `1mv` — the label is literal. Auto Tier 3 validate would have done it for you, but for whatever reason didn't (or hasn't yet). The `.lds` is NOT safe to delete. |
| `Touched` (yellow) | Sidecar present but file mtime differs from when it was hashed | Run `check 1` to confirm content and self-heal |
| `Changed` (orange) | Sidecar present but file size differs | Investigate — the `.ldf` is not the file the sidecar was written for |
| `INVALID` (bold red) | A `check` run found a hash mismatch | Treat as a corruption alert; do not delete anything |
| `Verifying` (bright yellow, animated) | A Tier 2 or Tier 3 validation is running right now | Wait — it'll resolve to one of the states above |
| `Hashing…` (cyan, flashing) | The auto-checksum job is running | Wait — it'll resolve to one of the states above |
| `Processing` (blue, animated) | The compress itself is still running | Wait |

Everything else (READY, QUEUED, FAILED) means the compress step itself hasn't reached a finished `.ldf` yet, so the question of "is the `.lds` safe to delete?" doesn't apply.

The rule is simple: **`Validated` in the COMPRESS column = `.lds` safe to delete. Anything else = no.**

`Touched` and `Changed` tell you *what kind of change happened* — and therefore how worried to be — without having to re-hash anything. A copy roundtrip that bumped only the mtime shows `Touched` (safe to re-check); a file that's grown or shrunk shows `Changed` (something is wrong).

### The cheap-check trick

The WCC determines `Validated` / `Touched` / `Changed` **without re-hashing the file**. When a hash is recorded, the file's size and mtime are recorded alongside it. The matrix status check is just:

1. Read the project's validation log (small text file)
2. `stat()` each tracked file (microseconds)
3. Compare size + mtime to the recorded values:
   - both match → `Validated`
   - size matches, mtime differs → `Touched`
   - size differs → `Changed`

This is fast enough to run on every WCC refresh (4 Hz). Real hash verification happens only when you explicitly run `check N`.

### Self-heal on a successful check

When `check N` re-hashes a `Touched` file and the hash still matches, the toolkit appends a fresh identity record (with the current size + mtime) and refreshes the `.sha256` sidecar. The matrix cell drops back to `Validated` on the next refresh. This means a Finder/SMB roundtrip that bumped mtimes can be cleaned up with a single `check` — no need to manually re-hash or edit any logs.

## What should I actually do about a `Touched` row?

Short answer: **it's optional, and `check N` is cheap.**

`Touched` is an *information* signal, not an alert. The toolkit is saying "the file size still matches what I recorded, but its mtime has been bumped — that's not proof of corruption, just a one-less-proof-point situation." A content modification that perfectly preserved the recorded byte count is vanishingly unlikely without intent, so for everyday-level archival assurance the row can be left alone. If you want to convert "almost certainly fine" into "confirmed fine," run `check N` — and the toolkit will only re-hash the files that actually need it.

By default, `check N` skips files that are already `Validated` and only re-hashes the `Touched` / `Changed` / `INVALID` ones. For the common case where one small sidecar (e.g. `.json`) got touched by a copy operation, that means a sub-second check, not a multi-minute one. Pass `check N --all` if you want a thorough re-verify of every tracked file (e.g. an annual integrity sweep).

### Re-check cost

Re-checking just streams the bytes through SHA-256 — it does **not** decode, re-encode, or run any pipeline step. Approximate times on NVMe storage for a 2.5-hour tape's worth of files:

| Files re-checked | Size | Hash time |
|---|---|---|
| Only the `.json` metadata | ~700 B | instant |
| Only the `.flac` audio | ~2.5 GB | ~5 s |
| Only the `_aligned.flac` | similar | ~5 s |
| Only the `.ldf` compressed master | ~270 GB | ~90 s |
| Only the `.lds` raw RF | ~400 GB | ~2 min |
| Full project, all originals + intermediates | ~700 GB | ~3–4 min |

For comparison: a compress (`1M`) takes ~45 minutes on the same tape, and a Tier 3 `.ldf` validation (`1mv`) takes about the same. Re-check is orders of magnitude cheaper.

### Rule of thumb

- **One small sidecar `Touched`** (e.g. `.json` after a Finder copy) — ignore it, or run `check N` for a sub-second clear.
- **A big payload file `Touched`** (`.lds` / `.ldf` / `_final.mkv`) — run `check N`; the ~90 s–2 min spent is worth knowing the file is still bit-for-bit what you recorded.
- **`Changed`** — investigate first, don't just clear it. Size mismatch means something actually wrote different bytes; the question is *what* and *why*.
- **`INVALID`** — treat as a corruption alert. The validation log records which file mismatched.

If `check N` keeps reporting `Touched` despite a successful clear, the file is being modified between checks — figure out what's writing to it (a sync agent, an indexer, a media tool re-tagging metadata) before deciding whether to keep the file.

## The validation log

Every project has a single `<basename>_validation.log` file alongside its captures. It's an append-only plain text log — each event (capture-time hash, post-step hash, check pass/fail, full Tier 3 validation) adds a section.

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

[2026-05-23T09:00:00] Check: re-hash + compare to log  →  PASS — all hashes match prior record
  total elapsed:  178s

    .lds      MATCH    abc123...
    .flac     MATCH    def456...
    .json     MATCH    789abc...
    .ldf      MATCH    a1b2c3...

[2026-05-23T09:03:00] Check: identity refresh (post-MATCH self-heal)  →  DONE

  File identity + checksums (SHA-256):
    .lds       453,144,739,840 bytes  mtime 2026-05-23T08:30:00  abc123...
    .flac        2,572,924,105 bytes  mtime 2026-05-23T08:30:00  def456...
    …
```

The "identity refresh" block is what self-heals a `Touched` state — by re-recording the current mtime alongside the same hash, future cheap-checks see the file as `Validated` again.

## Portable `.sha256` sidecars

Each hashed file gets a `<filename>.sha256` companion in the standard `sha256sum -c` format:

```
b94d27b9934d3e08a52e52d7da7dabfac484efe37a5380ee9088f7ace2efcde9 *My Tape.ldf
```

The leading `*` marks binary mode (which is what we always use). Both `sha256sum` and `shasum` accept this format.

Verifying without the toolkit:

```bash
cd /path/to/captures
sha256sum -c "My Tape.ldf.sha256"
# My Tape.ldf: OK
```

The sidecars are refreshed every time the toolkit records or confirms a hash — including after `check N` matches on a `Touched` file. If you delete a file, its `.sha256` becomes meaningless; you can delete it too.

## Vocabulary

Several similar-looking words mean distinct things in the toolkit:

| Term | Meaning |
|---|---|
| **validate** | Tier 1/2/3 `.ldf` validation. Does the compressed master decode to the same number of samples as the source `.lds`? The `1mv` command and the `.ldf.validated` sidecar live in this vocabulary. See [[Compress Validation]]. |
| **check** | Re-compute SHA-256 of recorded files and compare to the log. The `check N` command lives here. Confirms files haven't been silently modified or corrupted. |
| **hash** | Record a new SHA-256. The `hash N` command lives here. Only fills in gaps for files that have never been hashed. |
| **`Validated` state** | The matrix's term for "this file's recorded identity still matches what's on disk." Not the same as `validate` (Tier 3) — every file step uses `Validated` for its own hash state. |
| **`Verifying` state** | The matrix's term for "a Tier 2 or Tier 3 `.ldf` validation is currently running for this row." Appears only in the `Compress` column. |

## Manual commands reference

| Command | What it does |
|---|---|
| `hash 1` | Queue checksum job(s) for any of project 1's files lacking a hash. Skips files already validated. |
| `check 1` | Re-hash project 1's `Touched` / `Changed` / `INVALID` files and compare to recorded hashes. Skips files already `Validated` (the cheap state check already confirms those). Logs MATCH or MISMATCH; clears `Touched` on MATCH; flips matrix to `INVALID` on MISMATCH. (`verify 1` works as a legacy alias.) |
| `check 1 --all` | Same as `check 1` but re-hashes **every** tracked file regardless of state — the thorough archive sweep. |
| `1mv` | Tier 3 full validation: decode the entire `.ldf`, count samples, compare to expected from `.lds` size. Records full checksums of all 3 originals + the `.ldf`. Writes a `.ldf.validated` sidecar on PASS. |

`1mv` is the most thorough check; `check N` is faster (just hash compare on the files that need it); `check N --all` is the full-project hash sweep; `hash N` is a one-time fill-in for existing data.

## Configuration

A global toggle controls automatic hashing:

```
Main menu → 2 (VHS-Decode) → 3 (Performance Settings) → 5 (Toggle Auto-checksum)
```

Default: **on**. When off, no automatic hashing happens — you can still manually hash via `hash N` / `check N` at any time.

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

1. **Capture** → 5 s cancel window → 3 originals hashed automatically; `.sha256` sidecars written.
2. **Compress** → after Tier 2 validation passes → `.ldf` hashed automatically. Matrix shows `Hashing…` → `Validated`. `.ldf.sha256` sidecar written.
3. **Decode / Export / Align / Final-mux** → each step's outputs hashed after success. Same `Hashing…` → `Validated` flow, same sidecar treatment.
4. **Before deleting the source `.lds`** → run `1mv` for the definitive full validation; the log records all checksums together as the "I trust this master" snapshot, and a `.ldf.validated` sidecar appears.
5. **After moving / copying archives** → if files come back `Touched`, run `check N` to confirm and self-heal. If they come back `Changed`, investigate before trusting them.
6. **Periodic re-check** (optional, e.g. before migration / once a year) → run `check N` to confirm nothing has changed.

If `check N` ever reports `INVALID`, the validation log records exactly which file mismatched. Don't delete anything until you've understood why.

## Related

- [[Compress Validation]] — three-tier compress validation (Tier 1 seek check, Tier 2 FLAC integrity, Tier 3 full decode)
- [[Workflow Control Centre]] — the WCC interface where checksum commands run
- [[Pipeline Overview]] — overall pipeline workflow
