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
| **Reverse field order** | `--reverse` | Reverse field order | Incorrectly captured field order |
| **Force B&W** | `--bw` | Force B&W output | Force B&W even with colour source |
| **No dropout correction** | `--no-dropout-correct` | Skip dropout correction | Special cases only |
| **Odd field first** | `--oftest` | TFF output mode | Specific output requirements |

## Reverse Field Order - Automatic Handling

The "Reverse field order" flag deserves special attention. When enabled, the toolkit automatically handles a complex process:

### The Problem

`tbc-video-export --reverse` requires `--no-dropout-correct` to be set. But you probably still want dropout correction applied!

### The Solution

When you enable "Reverse field order", the toolkit automatically:

1. **Pre-processes** the TBC file with `ld-dropout-correct --reverse`
2. **Creates** a temporary corrected TBC file with reversed fields
3. **Exports** using `tbc-video-export --reverse --no-dropout-correct` on the temp file
4. **Cleans up** temporary files after export completes

You don't need to understand this process - just enable the flag and it works correctly.

### When to Use Reverse Field Order

Use this flag when:
- Video appears to have incorrect interlacing (comb artifacts)
- Fields appear swapped causing jerky playback
- A VCR captures with non-standard field order

## B&W Source Workflow

For black & white source material, enable:

1. **Decode flag**: Skip chroma - Speeds up decode by skipping colour processing
2. **Export flag**: Luma only - Outputs B&W video without colour processing

This significantly reduces processing time for B&W content.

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
