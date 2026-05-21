# Project Flags

Project flags allow you to configure decode and export options on a per-project basis. This is useful when different tapes require different processing - for example, a black & white home movie needs different settings than a colour recording.

## Accessing Project Flags

In the [[Workflow Control Centre]], type the project number followed by `X`:

```
1X    # Open flags for project 1
3X    # Open flags for project 3
```

This opens a multi-page dialog where you can enable/disable flags.

## Flag Indicator

Projects with custom flags show `[X]` in the Flags column of the project matrix:

```
│ 3  │ HomeMovies      │   OK    │   OK   │  OK    │ READY │   -   │  [X]  │
```

## Decode Flags

These flags control the `vhs-decode` step:

| Flag | CLI Flag | Description | When to Use |
|------|----------|-------------|-------------|
| **Reverse field order** | `--reverse` | Reverse field order during decode | Video has wrong field order (see below) |
| **Skip chroma** | `--skip_chroma` | Skip chroma decoding | B&W source material - faster decode |
| **No resample** | `--no_resample` | Disable resampling | Already enabled by default |
| **Recheck phase** | `--recheck_phase` | Recheck phase every frame | Already enabled by default |
| **IRE0 adjust** | `--ire0_adjust` | Adjust black level to IRE 0 | Already enabled by default |
| **High boost** | `--high_boost` | High frequency boost filter | Poor quality source with soft video |
| **No dropout detect** | `--nodd` | Disable dropout detection | Sources with unusual characteristics |

### Default Decode Flags

The toolkit applies these flags by default for all projects:
- `--no_resample`
- `--recheck_phase`
- `--ire0_adjust`

You don't need to enable these manually.

## Export Flags

These flags control the `tbc-video-export` step:

| Flag | CLI Flag | Description | When to Use |
|------|----------|-------------|-------------|
| **Luma only** | `--luma-only` | Output B&W video | B&W source material |
| **Letterbox** | `--letterbox` | Add letterboxing | Widescreen content on 4:3 tape |
| **Fix field order** | `--reverse` | Fix field order on already-decoded TBC | Already decoded with wrong field order |
| **Force B&W** | `--bw` | Force B&W output | Force B&W even with colour source |
| **No dropout correction** | `--no-dropout-correct` | Skip dropout correction | Special cases only |
| **Odd field first** | `--oftest` | TFF output mode | Specific output requirements |

## Reverse Field Order

There are two places to apply field order reversal:

### Option 1: At Decode Time (Recommended)

Enable **"Reverse field order"** in the **Decode Flags** page. This applies `--reverse` during vhs-decode:

- Efficient - no temporary files needed
- Processes directly from RF to TBC with correct field order
- Use this for new decodes when you know field order is wrong

### Option 2: At Export Time (For Already-Decoded Files)

Enable **"Fix field order"** in the **Export Flags** page. This fixes already-decoded TBC files:

- Creates temporary reversed TBC files using `ld-dropout-correct --reverse`
- Takes longer and uses more disk space
- Useful when you've already decoded and discovered the field order is wrong

The export-time fix automatically:
1. Pre-processes the TBC file with `ld-dropout-correct --reverse`
2. Creates temporary corrected TBC files (luma and chroma)
3. Exports using `tbc-video-export --reverse --no-dropout-correct`
4. Cleans up temporary files after export completes

### How to Determine if You Need Reverse

1. Decode a short segment (use [[Segment Mode]]) without reverse
2. Open in `ld-analyse`
3. Look for combing/interlacing artifacts on motion
4. Toggle "Reverse field order" in ld-analyse's view menu
5. If toggling makes it look better, you need reverse

### When to Use Reverse Field Order

Use reverse when:
- Video appears to have incorrect interlacing (comb artifacts)
- Fields appear swapped causing jerky playback
- A VCR captures with non-standard field order

## B&W Source Workflow

For black & white source material, enable:

1. **Decode flag**: Skip chroma - Speeds up decode by skipping colour processing
2. **Export flag**: Luma only - Outputs B&W video without colour processing

This significantly reduces processing time for B&W content.

## Compress Flags

These flags control validation behaviour for the `lds-compress` step (`.lds` → `.ldf` master). They don't change how the compress itself runs — they control how thoroughly the toolkit checks that the resulting `.ldf` is actually complete before marking the job successful.

| Flag | Description | When to Use |
|------|-------------|-------------|
| **FLAC integrity check after compress** | Stream the `.ldf` through `ld-ldf-reader` post-compress to verify every FLAC frame's CRC decodes cleanly end-to-end. | **On by default** — disable only if you want faster turnaround and are comfortable with the always-on structural seek check alone. |

See [[Compress Validation]] for the full three-tier validation model: the always-on structural seek check (Tier 1), this toggleable end-to-end FLAC integrity test (Tier 2), and the user-initiated `1mv` full sample-count check (Tier 3).

## Flag Configuration Storage

Flags are stored in `config/project_flags.json`:

```json
{
  "version": 1,
  "projects": {
    "HomeMovies": {
      "decode": {
        "skip_chroma": true
      },
      "export": {
        "luma_only": true
      }
    },
    "WeddingTape": {
      "export": {
        "reverse": true
      }
    }
  }
}
```

You can edit this file directly if needed, but using the UI is recommended.

## Tips

1. **Test first** - Use [[Segment Mode]] to test your flag settings on a short segment
2. **B&W projects** - Enable both "Skip chroma" (decode) and "Luma only" (export)
3. **Field order issues** - Try "Reverse field order" if video looks wrong
4. **Check the indicator** - The `[X]` column shows which projects have custom flags
5. **Flags persist** - Settings are saved and survive restarts
