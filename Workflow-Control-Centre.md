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
┌────┬─────────────────┬─────────┬──────────┬───────────┬────────┬────────┬────────┬───────┐
│ #  │ Project         │ Capture │ Decode   │ Compress  │ Export │ Align  │ Final  │ Flags │
├────┼─────────────────┼─────────┼──────────┼───────────┼────────┼────────┼────────┼───────┤
│ 1  │ MovieNight1985  │   VAL   │   READY  │     —     │   —    │   —    │   —    │       │
│ 2  │ WeddingTape     │   VAL   │  45.2% ⏵ │     —     │   —    │   —    │   —    │       │
│ 3  │ HomeMovies      │   VAL   │    OK    │    VAL    │  VAL   │ READY  │   —    │ [X]   │
│ 4  │ Softball        │   VAL   │    OK    │ VFY 42% ⏵ │   —    │   —    │   —    │       │
│ 5  │ OldTape         │   VAL   │    OK    │    VAL    │  VAL   │  VAL   │  VAL   │       │
│ 6  │ ArchivedClip    │  ARCH   │   ARCH   │   ARCH    │  ARCH  │  ARCH  │  ARCH  │       │
└────┴─────────────────┴─────────┴──────────┴───────────┴────────┴────────┴────────┴───────┘
```

In a real terminal, progress cells fill multiple lines and are **colour-coded by state**: a running decode (PROCESSING) shows a *blue* bar, post-compress Tier 2 validation (VERIFYING) shows a *bright yellow* bar with the `VFY` prefix, an auto-checksum (HASHING) shows flashing bright cyan, and so on. The single-line ASCII sample above shows the prefix labels (`VFY`, `HASH`, `QUE`) that flag the non-PROCESSING progress states; PROCESSING cells are left unlabelled because the column name (Decode, Compress, etc.) already identifies the work.

The Decode column tops out at `OK` rather than `VAL` even when decode completes successfully — decode outputs (`.tbc`, `.tbc.json`) are intentionally not hash-tracked because they're regenerable from the `.ldf`. Every other pipeline step *is* hashed, so its cell goes through `OK → HASH → VAL` over the few seconds following completion.

### Status indicators (every state)

Each cell shows one of the following. Cells with a live progress bar **colour the bar and the percent text by the state**, so PROCESSING (blue), VERIFYING (yellow), and HASHING (cyan) are visually distinct at a glance. The three post-step progress states also include a short label prefix so they remain distinguishable in monochrome terminals or for users who don't have the colour map memorised.

| Status | Cell label | Colour | Meaning |
|---|---|---|---|
| MISSING | `—` | dim grey | Prerequisites not satisfied; can't start yet. |
| READY | `READY` | white | Prerequisites met; can be started. |
| QUEUED | `QUE 0.0%` (with bar) | dim grey | Waiting in the job queue for a free slot. |
| PROCESSING | `XX.X%` (with bar) | **blue** | The step itself is running. Cell shows live percent, MB/s or fps, and ETA. No prefix — the column name already identifies the work. |
| COMPLETE | `OK` | green | Step finished successfully; no hash recorded yet. |
| VALIDATED | `Validated` | bright green | **COMPRESS column:** `.ldf.validated` sidecar present and hash current — the `.lds` is safe to delete. **Other columns:** the file's recorded hash still matches what's on disk. |
| NEEDS 1MV | `Needs 1mv` | green | **COMPRESS column only.** The `.ldf` is there but the `.ldf.validated` sidecar is missing — Tier 3 hasn't passed, the `.lds` is NOT safe to delete. The label tells you the exact command to run. |
| HASHING | `Hashing…` | bright cyan, flashing | A checksum job is computing the hash for this step's outputs. Transient — flips to `Validated` (or `Touched`/`Changed`/`INVALID`) when done. |
| VERIFYING | `VFY XX.X%` (with bar) | **bright yellow** | An `Nmv` Tier 3 round-trip validation **or** the post-compress Tier 2 FLAC integrity job is running. Shown only on the COMPRESS column. The `VFY` prefix flags this as a post-step phase, not the compress itself. |
| TOUCHED | `Touched` | yellow | A hash was recorded earlier; the file's size still matches but its **mtime** has changed. Content almost certainly fine — Finder, SMB, or `rsync` without `-t` are common causes. Run `check N` to confirm and self-heal back to `Validated`. |
| CHANGED | `Changed` | orange | A hash was recorded earlier and the file's **size** has changed. Content has definitely changed — investigate before trusting the file. |
| INVALID | `INVALID` | bold red | An explicit `check` re-hashed the file and the new hash disagrees with the recorded one — file may be corrupt. |
| FAILED | `FAIL` | red | The job for this step's most-recent run failed. Check the job line for the error message. |
| VIDEO_ONLY | `VIDEO_ONLY` | orange | The project has no audio capture; only video steps will run. |
| ARCHIVED | `ARCH` | bright magenta | Project has been staged for archive (a `<basename>.intermediate/` subfolder exists). All steps display ARCHIVED until you `unstage N`. |
| (flags) | `[X]` | — | Project has custom decode/export/compress/align/audio/segment flags configured. |

**The "is compress still going?" rule of thumb:** if the Compress cell is *blue* with no prefix, the actual compress is running. If it's *bright yellow* with `VFY`, the compress finished and the post-write Tier 2 FLAC integrity validation is running. If you can't tell them apart, the colours aren't working in your terminal and you can fall back to the prefix — VFY means verification, no prefix means the step itself.

### Job list

Below the matrix, a panel lists currently-running and queued jobs, numbered `J1`, `J2`, … Each line shows project name, step, status, progress, rate, and ETA.

### Resources panel

A small panel on the right side of the layout shows live system resource usage:

```
┌── Resources ──┐
│ CPU:  ██░░ 25%│
│ RAM:  ████ 41%│
│ Disk: █░░░ 12%│
│ GPU:  █░░░  8%│   ← NVIDIA only; rows silently skipped on non-NVIDIA systems
│ VRAM: █░░░ 19%│
└───────────────┘
```

- **CPU / RAM / Disk** come from `psutil` (sampled at 0.1 s for CPU, instantaneous for RAM and disk).
- **GPU / VRAM** come from `nvidia-smi --query-gpu=utilization.gpu,memory.used,memory.total`. The probe runs once on startup (`shutil.which`); if `nvidia-smi` isn't present, the two rows are silently skipped — no error, no layout shift. Multi-GPU systems show the primary GPU (sufficient for a status panel). Subprocess invocations are cached at 0.5 s TTL so the WCC's 4 Hz UI refresh doesn't translate into four `nvidia-smi` calls per second.

When running compress in GPU mode (`compress_use_gpu = True` in `config.json`, which uses `ld-compress -a` / `flaldf` / OpenCL), the GPU row should jump to 80–100% and VRAM should rise by a couple of GiB for the duration of the compress. After compress completes the GPU drops back to idle while the post-compress Tier 2 `compress-validate` job runs — that one is CPU-only (it streams the `.ldf` through `ld-ldf-reader`).

## Command reference

Commands are typed into the input bar at the bottom and confirmed with Enter. Case-insensitive. This section is the complete reference — every command the WCC accepts is in one of the tables below.

### Run pipeline steps

Coordinate system: project number + step letter. Step letters: **D**ecode, co**M**press, **E**xport, **A**lign, **F**inal mux, fla**X** dialog.

| Command | Action |
|---|---|
| `1D` | Start decode for project 1 (uses configured PAL/NTSC default). |
| `1DP` / `1DN` | Start decode forcing **PAL** or **NTSC**. |
| `1M` | Start compress for project 1 (`.lds` → `.ldf`). Independent of decode — can run in parallel. |
| `1E` | Start export for project 1 (`.tbc` → `_ffv1.mkv`). |
| `1A` | Start audio align for project 1. |
| `1F` | Start final mux for project 1. |
| `1X` | Open project 1's flags dialog. See [Flags dialog](#flags-dialog-x) below and [[Project Flags]]. |
| `auto` | Queue every step that's currently `READY` across all projects. Useful for batch overnight runs. |

### Validation, hashing, archive staging

These operate on a whole project rather than one step.

| Command | Action |
|---|---|
| `1mv` | Run a Tier 3 `.ldf` round-trip validation for project 1 — the manual `.ldf`-vs-`.lds` sample-count check. On PASS, writes a `<basename>.ldf.validated` sidecar, which is the gate for safely deleting the source `.lds`. See [[Compress Validation]]. |
| `hash 1` | Hash any of project 1's tracked files that don't yet have a recorded hash in `<basename>_validation.log`. Also writes a portable `<file>.sha256` sidecar next to each hashed file. |
| `check 1` | Re-hash project 1's `TOUCHED` / `CHANGED` / `INVALID` files and compare against the recorded values. Skips files already `VAL` (the cheap state check has already confirmed those). Matches refresh the recorded identity (clearing `TOUCHED`); mismatches flip matrix cells to `INVALID`. (`verify 1` is accepted as a backwards-compatible alias.) Append `--all` (`check 1 --all`) to force a full re-hash. See [[Checksums and Verification]]. |
| `stage 1` | Move project 1's intermediate files (`.lds`, `.tbc`, `_chroma.tbc`, `.tbc.json`, decode `.log`, `_ffv1.mkv`, `_aligned.flac`, align watchdog log) into a `<basename>.intermediate/` subfolder. Matrix row flips to `ARCH`. **Refuses unless `.ldf.validated` exists.** Reversible via `unstage`. |
| `unstage 1` | Move project 1's intermediate files back to the top level and remove the (now-empty) `.intermediate/` subfolder. |

### Re-run, stop, clean

| Command | Action |
|---|---|
| `force 2d` | Force-overwrite + re-run a step (here: decode for project 2). Required to re-run any step in `COMPLETE`/`VAL`/`TOUCHED`/`CHANGED`/`INVALID`/`HASH`. For decode specifically, also synchronously deletes existing `.tbc` / `_chroma.tbc` / `.tbc.json` / decode `.log` before queuing so the matrix doesn't briefly mis-read the leftover as `COMPLETE`. Other steps don't yet pre-delete. |
| `stop 1e` | Stop one project+step job — cancels if queued, terminates if running. |
| `stop all` | Stop everything immediately (terminate running + cancel queued). |
| `cancel queue` | Cancel all queued jobs but let currently-running ones finish. |
| `clean 1e` | Reset a stuck progress display for one step (used when a previous WCC died mid-job and left the entry in a confused state). |
| `clean failed` | Remove all `FAILED` entries from job history (resets the failed-count display). |
| `clean cancelled` | Remove all `CANCELLED` entries from job history. |
| `clean history` | Remove all completed / failed / cancelled entries from job history. |

### Selection

| Command | Action |
|---|---|
| `1` … `9` | Select a project. Status bar shows project info; subsequent select-dependent commands (`D`, `R`) act on this project. |
| `J1` … `J9` | Select a job from the running / queued job list. |
| `D` | Show detailed information for the selected project or job. |
| `R` | Retry a selected failed step (re-queues it). |
| `X` | When a *job* is selected, stops it. (When typed as part of `1X`, opens the flags dialog instead.) |

### Other

| Command | Action |
|---|---|
| `H` | Show in-app help. |
| `Q` | Quit back to the main menu. |
| `cleanup` | Clean `/tmp` temp files (`ffmpeg_*`, `tbc_*`, `vhs_*`, `tmp*`, etc.). |
| `settemp` | Pick the disk with the most free space and set it as `$TMPDIR` for this session (useful when `/tmp` is full). |

## Flags dialog (`X`)

Pressing `X` (or typing `1X`, `2X`, etc.) opens a per-project settings dialog with five pages, navigated with arrow keys. Settings are saved automatically per-project to `config/project_flags.json`.

| Page | Title | Purpose |
|---|---|---|
| 1 | Decode flags | `vhs-decode` options — `no_resample`, `recheck_phase`, `ire0_adjust` (the three on-by-default), `skip_chroma`, `non_linear_deemphasis`, `sub_deemphasis`, `high_boost`, `sharpness`, `nodd`. |
| 2 | Export flags | `tbc-video-export` options — `luma_only`, `letterbox`, `field_order_bff` (fast metadata-only reverse), `fix_reverse` (slow byte-level reverse), `bw`, `no_dropout_correct`, `chroma_decoder`, `chroma_gain`. |
| 3 | Audio flags | Final-mux audio overrides — `resample_target` (none / 48000 / 96000 / 192000), `audio_format` (flac / wav), plus legacy `resample_48k` / `output_wav` booleans. |
| 4 | Compress flags | `flac_integrity_check` — on by default; gates the auto-queued post-compress Tier 2 `compress-validate` job. |
| 5 | Segment configuration | Partial decode/export for testing — see [[Segment Mode]]. |

**`vhs-decode` does not have a `--reverse` flag** — field-order reversal happens at export time only (via `field_order_bff` for fast metadata-only or `fix_reverse` for slow byte-level rewrite). The toolkit transparently handles the `ld-dropout-correct --reverse` + `tbc-video-export --reverse --no-dropout-correct` sequencing the slow path requires.

See **[[Project Flags]]** for the full per-flag detail (every flag, what it does, when to use it, defaults, and how the `field_order_bff` vs `fix_reverse` choice works).

## Automatic features

### PAL/NTSC auto-detection

Video standard is auto-detected from the capture metadata `.json`. You don't normally need to override it — but the `1DP` / `1DN` commands force PAL or NTSC if the metadata is wrong or missing.

### Reverse field order handling

Two export-side options, both on Page 2 of the flags dialog:

- **`field_order_bff`** (fast, metadata-only) — tags the output as BFF so players/NLEs present fields in the right order. No temp file. Try this first.
- **`fix_reverse`** (slow, byte-level) — pre-passes the `.tbc` through `ld-dropout-correct --reverse` into a scratch file (~size of the source), then runs `tbc-video-export --reverse --no-dropout-correct` on that. The toolkit handles the required `--no-dropout-correct` sequencing automatically and cleans up the scratch file after export. Use only when a downstream tool ignores BFF metadata.

`vhs-decode` itself has no `--reverse` flag — there is no decode-time reverse option. See [[Project Flags]] for the full rationale and how to decide between the two.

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
            └── (optional Nmv → .ldf.validated, then `stage N` to archive)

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
1M         # compress .lds → .ldf  (can run any time after capture; independent of decode)
1D         # decode .lds → .tbc
1E         # export .tbc → _ffv1.mkv
1A         # align audio (if audio capture exists)
1F         # final mux
1mv        # validate the .ldf round-trip → writes .ldf.validated
stage 1    # move intermediates aside, ready to archive
```

Order is mostly flexible — compress and decode can run in parallel (they both consume the `.lds`); align can run any time after capture; only export depends on decode, and only final depends on export + align. The `auto` command picks an efficient order automatically.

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

The `.ldf.validated` sidecar is the gate. Once it exists, the source `.lds` is safe to delete — directly, or via the optional `stage` housekeeping flow below.

**Fastest path (manual):**

```
1M                                   # compress .lds → .ldf      (~45 min, 2.5 h tape)
1mv                                  # Tier 3 round-trip check   (~45 min)
# … wait for ✓ Validate PASS + Sidecar: Project.ldf.validated
rm "Project.lds"                     # the .lds is now safely deletable
```

**Fully unattended (set per project):**

`1X` → COMPRESS FLAGS → enable "Auto Tier 3 validate after compress". The toolkit will then auto-enqueue Tier 3 the moment compress finishes; you can `rm` the `.lds` as soon as `.ldf.validated` appears, no second command needed. (See [[Compress Validation]] for details.)

**With the `stage` housekeeping move (optional, keeps `.lds` reversible):**

```
1mv                                  # or rely on auto_tier3_validate
# … wait for ✓ Validate PASS + Sidecar: Project.ldf.validated
stage 1                              # move .lds + intermediates into Project.intermediate/
# … verify the archive set looks right at the top-level
rm -rf "Project.intermediate"        # when you trust the move; outside the WCC
```

The `stage` step is purely organisational — it tidies the archive folder. It does *not* add safety beyond what `.ldf.validated` already proved.

## Tips

- **Test first** — use [[Segment Mode]] (page 5 of the flags dialog) to decode a 2-minute segment before committing to a full decode.
- **Watch the colours** — for the COMPRESS column specifically, bright green `Validated` is the **only** state where the `.lds` is safe to delete (it means the `.ldf.validated` sidecar is present and the file is unchanged). Green `Needs 1mv` literally tells you what to run; yellow `Touched`/orange `Changed` flag a file that's drifted from its recorded state; red `INVALID` is a corruption alert. Other columns use `Validated` to mean "hash is current" — they don't have a Tier-3 gate.
- **`force` deletes first** — running `force 2d` deletes existing decode outputs before queuing, so the matrix doesn't briefly mis-read leftover files as `COMPLETE`. The same isn't (yet) true of other steps; check the cell goes through `PROCESSING` not straight to `COMPLETE` if in doubt.
- **`Nmv` is the gate** — never delete a `.lds` without first running `Nmv` and seeing a `.ldf.validated` sidecar appear. The wiki page [[Compress Validation]] explains why.
- **`.sha256` sidecars are portable** — every hashed file gets a `<file>.sha256` companion in `sha256sum -c` format. Anyone with stock `sha256sum` / `shasum` / `Get-FileHash` can verify the file without this toolkit.
- **Debugging the matrix** — if a cell shows a status you don't expect, start the toolkit with `DDD_WORKFLOW_DEBUG=1 python3 ddd_main_menu.py` and read `workflow_debug.log`. It's off by default because it's verbose and costs CPU on every refresh. See [[Troubleshooting#workflow-debug-log-ddd_workflow_debug1|Troubleshooting → Workflow debug log]].
- **`stage` is reversible** — it moves, doesn't delete. You can `unstage` at any time. Only `rm -rf` the `.intermediate/` directory when you're satisfied.

## Related pages

- [[Pipeline Overview]] — what each step actually does
- [[Project Flags]] — full details on the per-project flag dialog
- [[Segment Mode]] — testing partial decodes
- [[Audio Synchronisation]] — the alignment step in depth
- [[Compress Validation]] — Tier 1/2/3 validation, `.ldf.validated`, and `Nmv`
- [[Checksums and Verification]] — auto-checksum, `hash N`, `check N`, `.sha256` sidecars
- [[Prioritisation and Queuing]] — concurrent-job cap, CPU pinning, storage-aware rules
- [[Progress Reporting]] — how percent / rate / ETA are computed per step
