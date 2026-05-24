# Workflow Control Centre

The Workflow Control Centre is the main interface for processing your VHS captures. It displays a matrix view of every discovered project against every pipeline step, plus the current job queue.

## Accessing the Control Centre

From the main menu:

1. Select **Menu Option 2** — Workflow Control Centre

Or directly:

```bash
python3 workflow_control_centre.py
```

## Understanding the Interface

### Project Matrix

The matrix shows every discovered project as a row and every workflow step as a column:

```
┌────┬──────────────────┬─────────┬──────────┬──────────┬────────┬────────┬───────┬───────┐
│ #  │ Project          │ Capture │ Decode   │ Compress │ Export │ Align  │ Final │ Flags │
├────┼──────────────────┼─────────┼──────────┼──────────┼────────┼────────┼───────┼───────┤
│ 1  │ MovieNight1985   │ ✓ VAL   │ READY    │     —    │   —    │   —    │   —   │       │
│ 2  │ WeddingTape      │ ✓ VAL   │ 45.2% ⏵  │     —    │   —    │   —    │   —   │       │
│ 3  │ HomeMovies       │ ✓ VAL   │ ✓ VAL    │ ✓ VAL    │ ✓ VAL  │ READY  │   —   │ [X]   │
│ 4  │ Softball         │ ✓ VAL   │ ✓ COMP   │ VERIFY⏵  │   —    │   —    │   —   │       │
│ 5  │ OldTape          │ ✓ VAL   │ ✓ VAL    │ ✓ VAL    │ ✓ VAL  │ ✓ VAL  │ ✓ VAL │       │
│ 6  │ ArchivedClip     │  ARCH   │  ARCH    │   ARCH   │  ARCH  │  ARCH  │  ARCH │       │
└────┴──────────────────┴─────────┴──────────┴──────────┴────────┴────────┴───────┴───────┘
```

### Status indicators (every state)

Each cell shows one of the following:

| Status | Colour (terminal) | Meaning |
|---|---|---|
| `—` (MISSING) | dim grey | Prerequisites not satisfied; can't start yet. |
| `READY` | white | Prerequisites met; can be started. |
| `QUEUED` | dim grey | Waiting in the job queue for a free slot. |
| `XX.X%` (PROCESSING) | blue, progress bar | Step is running. Cell shows live percent, MB/s or fps, and ETA. |
| `OK` (COMPLETE) | green | Step finished successfully; no hash recorded yet. |
| `VAL` (VALIDATED) | bright green | Step complete **and** its hash matches the recorded value — file hasn't changed since hashing. |
| `HASH` (HASHING) | bright cyan, flashing | A checksum job is currently computing the hash for this step's outputs. Transient — flips to `VALIDATED` (or `STALE`/`INVALID`) when done. |
| `VERIFY` (VERIFYING) | bright yellow, progress bar | An `Nmv` Tier 3 round-trip validation **or** the post-compress Tier 2 FLAC integrity job is running. Shown only on the Compress column. |
| `STALE` | yellow | A hash was recorded earlier but the file's size or mtime has changed since — re-hash or verify before relying on it. |
| `INVALID` | bold red | An explicit `verify` re-hashed the file and the new hash disagrees with the recorded one — file may be corrupt. |
| `FAIL` (FAILED) | red | The job for this step's most-recent run failed. Check the job line for the error message. |
| `VIDEO_ONLY` | orange | The project has no audio capture; only video steps will run. |
| `ARCH` (ARCHIVED) | bright magenta | Project has been staged for archive (a `<basename>.intermediate/` subfolder exists). All steps display ARCHIVED until you `unstage N`. |
| `[X]` (Flags column) | — | Project has custom decode/export/compress/align/segment flags configured. |

### Job list

Below the matrix, a panel lists currently-running and queued jobs, numbered `J1`, `J2`, … Each line shows project name, step, status, progress, rate, and ETA.

## Commands

Commands are typed into the input bar at the bottom and confirmed with Enter. Case-insensitive.

### Step actions (coordinate system)

Type a project number followed by a step letter:

| Command | Action |
|---|---|
| `1D` | Start **D**ecode for project 1 (uses configured PAL/NTSC default) |
| `1DP` | Start Decode forcing **PAL** |
| `1DN` | Start Decode forcing **NTSC** |
| `2M` | Start Co**m**press for project 2 |
| `3E` | Start **E**xport for project 3 |
| `1A` | Start **A**lign for project 1 |
| `2F` | Start **F**inal mux for project 2 |
| `1X` | Open the per-project flags dialog (see [Flags dialog](#flags-dialog-x) below) |

Step letters: **D**ecode, co**M**press, **E**xport, **A**lign, **F**inal, fla**X** dialog.

### Validation, hashing, archiving

| Command | Action |
|---|---|
| `1mv` | Run a Tier 3 `.ldf` round-trip validation for project 1 (the manual ldf-vs-lds sample-count check). On PASS, writes a `<basename>.ldf.verified` sidecar — the gate for safely deleting the source `.lds`. See [[Compress Validation]]. |
| `hash 1` | Hash any of project 1's tracked files that don't yet have a recorded hash in `<basename>_validation.log`. |
| `verify 1` | Re-hash project 1's tracked files and compare against the recorded values. Flips `STALE`/`VALIDATED`/`INVALID` accordingly. See [[Checksums and Verification]]. |
| `stage 1` | Move project 1's intermediate files (`.lds`, `.tbc`, `_chroma.tbc`, `.tbc.json`, decode `.log`, `_ffv1.mkv`, `_aligned.flac`, align watchdog log) into a `<basename>.intermediate/` subfolder. The matrix row flips to `ARCHIVED`. Refuses unless `.ldf.verified` exists. Reversible via `unstage`. |
| `unstage 1` | Move project 1's intermediate files back to the top level and remove the (now-empty) subfolder. |

### Project / job selection

| Command | Action |
|---|---|
| `1` … `9` (just the number) | Select a project. The status bar shows project info; subsequent select-dependent commands act on this project. |
| `J1` … `J9` | Select a job from the running/queued job list. |
| `D` (when something selected) | Show detailed information for the selected project or job. |

### Overwrite, stop, clean

| Command | Action |
|---|---|
| `force 2d` | Force-overwrite existing outputs and re-run decode for project 2. Required to re-run any step that's currently in `COMPLETE` / `VALIDATED` / `STALE` / `INVALID` / `HASHING`. For decode, also deletes existing `.tbc` / `_chroma.tbc` / `.tbc.json` / decode `.log` synchronously before queuing so the matrix doesn't briefly mis-read the leftover as `COMPLETE`. |
| `stop 1e` | Stop a specific project+step job. Cancels if queued; terminates if running. |
| `stop all` | Stop everything immediately (terminate running + cancel queued). |
| `cancel queue` | Cancel all queued jobs but leave any currently-running ones to finish. |
| `clean 1e` | Reset a stuck progress display for one step (used when a previous WCC died mid-job and left a job in a confused state). |
| `clean failed` | Remove all `FAILED` entries from job history (resets the failed-count display). |
| `clean cancelled` | Remove all `CANCELLED` entries from job history. |
| `clean history` | Remove all completed/failed/cancelled jobs from history. |
| `X` (when a job is selected) | Stop the selected job. |
| `R` (when something is selected) | Retry a failed job or restart a step. |

### Global

| Command | Action |
|---|---|
| `auto` | Queue every workflow step that's currently `READY` across all projects. Useful for batch overnight runs. |
| `H` | Show help. |
| `Q` | Quit back to the main menu. |
| `cleanup` | Clean up `/tmp` temp files (ffmpeg, tbc, vhs scratch). |
| `settemp` | Pick the disk with the most free space and set it as `$TMPDIR` for this session. |

## Flags dialog (`X`)

Pressing `X` (or typing `1X`, `2X`, etc.) opens a per-project settings dialog with five pages, navigated with arrow keys. Settings are saved automatically per-project to `config/project_flags.json`.

### Page 1 — Decode flags

`vhs-decode` options:

| Flag | Effect |
|---|---|
| Skip chroma | B&W decode only — skips chroma decoding. |
| High boost | Apply high-frequency boost filter. |
| No dropout detect | Disable dropout detection. |

(Plus a few less-common options — see the dialog for the live list.)

### Page 2 — Export flags

`tbc-video-export` options:

| Flag | Effect |
|---|---|
| Luma only | Output B&W video only. |
| Letterbox | Add letterboxing to the output. |
| **Reverse field order** | Reverses field order; the toolkit automatically handles the `ld-dropout-correct --reverse` + `tbc-video-export --reverse --no-dropout-correct` sequencing. |
| Force B&W | Force black-and-white output. |
| No dropout correction | Disable dropout correction during export. |
| Odd field first | TFF output mode. |

### Page 3 — Audio flags

Final-mux audio options (resample rate, codec, etc.). Defaults are project-aware; see [[Audio Synchronisation]] for the resample-rate guidance.

### Page 4 — Compress flags

`lds-compress` validation options. The notable one:

| Flag | Effect |
|---|---|
| FLAC integrity check | If enabled (default), a `compress-validate` job is auto-queued after every successful compress to run the Tier 2 FLAC integrity test (~10–20 min on a long capture, with its own progress bar in the matrix's Compress cell). Disabling skips Tier 2 — only Tier 1 structural check runs. See [[Compress Validation]]. |

### Page 5 — Segment Configuration

Configure partial decode/export for testing. See [[Segment Mode]].

| Preset | Effect |
|---|---|
| First 30 seconds | Quick decode test. |
| First 1 / 2 / 5 minutes | Progressively longer tests. |
| Custom | Enter your own start time and duration. |
| Clear | Remove segment configuration (decode/export the full capture). |

## Automatic features

### PAL/NTSC auto-detection

Video standard is auto-detected from the capture metadata `.json`. You don't normally need to override it — but the `1DP` / `1DN` commands force PAL or NTSC if the metadata is wrong or missing.

### Reverse field order

When the "Reverse field order" export flag is enabled, the toolkit transparently:

1. Runs `ld-dropout-correct --reverse` on the `.tbc` first into a scratch file.
2. Runs `tbc-video-export --reverse --no-dropout-correct` on that scratch file.
3. Cleans up the scratch file after export.

`tbc-video-export`'s `--reverse` requires `--no-dropout-correct`; the wrapper handles the sequencing automatically.

### Automatic checksumming

After every successful `compress`, `align`, `export`, and `final-mux`, a `checksum` job is auto-queued that records the output's SHA-256 in `<basename>_validation.log`. The matrix flips the step cell to `HASHING` while it runs and then `VALIDATED` once done. See [[Checksums and Verification]].

### Automatic post-compress Tier 2 validation

After a successful `lds-compress` (and assuming the per-project `flac_integrity_check` flag is on), a `compress-validate` job is auto-queued to run the Tier 2 FLAC integrity decode. The Compress cell flips to `VERIFYING` (bright yellow) with its own progress bar for the duration. See [[Compress Validation]].

### CPU-aware scheduling

Concurrent jobs aren't free-for-all — the scheduler caps concurrent decodes based on physical core count (default `floor(cores / 4)`), pins each decode to a disjoint L3 cache group, and dynamically keeps other CPU-heavy jobs (compress, export, final-mux) off the cores held by decodes. See [[Prioritisation and Queuing]].

### Live progress

Running jobs display real-time progress in both the matrix cell and the job line below. For decode/export this is frame-based (and frame-counted via the capture / TBC JSON). For compress this is kernel-side input-offset on Linux/macOS (exact, not estimated). For compress-validate and `Nmv` it's bytes-streamed-through-`ld-ldf-reader` against the expected lossless decode size. See [[Progress Reporting]].

## Workflow dependencies

Jobs have dependencies that must be satisfied before they can run (the matrix grays out steps whose prerequisites aren't met):

```
CAPTURE (video, .lds + .json)
    └── DECODE (.tbc + .tbc.json)
            └── EXPORT (_ffv1.mkv)
                    └── FINAL (_final.mkv) ← also requires ALIGN if audio exists
    └── COMPRESS (.ldf)
            └── (optional Nmv → .ldf.verified, then `stage N` to archive)

CAPTURE (audio, .flac)
    └── ALIGN (_aligned.flac) ─────────────────┘
```

- **Decode** requires `.lds` (or `.ldf`) + capture `.json`.
- **Compress** requires `.lds`.
- **Export** requires `.tbc` + `.tbc.json`.
- **Align** requires `.flac` audio + `.tbc.json`.
- **Final** requires `_ffv1.mkv` + (optionally) `_aligned.flac`.
- **Nmv** (manual) requires both `.ldf` and the source `.lds`.

## Typical workflows

### One project, end-to-end

```
1D         # decode
1E         # export
1A         # align (if audio capture exists)
1F         # final mux
1M         # compress the .lds → .ldf (any time after decode)
1mv        # verify the .ldf round-trip → writes .ldf.verified
stage 1    # move intermediates aside, ready to archive
```

### Batch overnight

```
auto       # queues every READY step across all projects
```

…then walk away. The scheduler will respect the decode cap and storage-aware rules.

### Re-run a step

```
force 1d   # force-overwrite outputs and re-run decode for project 1
```

### Reclaim disk space safely

```
1mv                                  # confirm round-trip on the .ldf
# … wait for ✓ Validate PASS + Sidecar: Project.ldf.verified
stage 1                              # move .lds + intermediates into Project.intermediate/
# … verify the archive set looks right in the top-level directory
rm -rf "Project.intermediate"        # when you trust the move; outside the WCC
```

## Tips

- **Test first** — use [[Segment Mode]] (page 5 of the flags dialog) to decode a 2-minute segment before committing to a full decode.
- **Watch the colours** — the four "post-completion" states say very different things: green `COMPLETE` = file exists but no hash; bright green `VALIDATED` = hash matches; yellow `STALE` = file changed since hash; red `INVALID` = hash mismatch. Treat anything other than VALIDATED with suspicion before deleting masters.
- **`force` deletes first** — running `force 2d` deletes existing decode outputs before queuing, so the matrix doesn't briefly mis-read leftover files as `COMPLETE`. The same isn't (yet) true of other steps; check the cell goes through `PROCESSING` not straight to `COMPLETE` if in doubt.
- **`Nmv` is the gate** — never delete a `.lds` without first running `Nmv` and seeing a `.ldf.verified` sidecar appear. The wiki page [[Compress Validation]] explains why.
- **`stage` is reversible** — it moves, doesn't delete. You can `unstage` at any time. Only `rm -rf` the `.intermediate/` directory when you're satisfied.

## Related pages

- [[Pipeline Overview]] — what each step actually does
- [[Project Flags]] — full details on the per-project flag dialog
- [[Segment Mode]] — testing partial decodes
- [[Audio Synchronisation]] — the alignment step in depth
- [[Compress Validation]] — Tier 1/2/3 validation, `.ldf.verified`, and `Nmv`
- [[Checksums and Verification]] — auto-checksum, `hash N`, `verify N`
- [[Prioritisation and Queuing]] — concurrent-job cap, CPU pinning, storage-aware rules
- [[Progress Reporting]] — how percent / rate / ETA are computed per step
