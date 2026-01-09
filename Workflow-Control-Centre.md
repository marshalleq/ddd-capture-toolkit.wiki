# Workflow Control Centre

The Workflow Control Centre is the main interface for processing your VHS captures. It provides a matrix view of all your projects and their status through the processing pipeline.

## Accessing the Control Centre

From the main menu:
1. Select **Menu Option 2** - Workflow Control Centre

Or directly:
```bash
python3 workflow_control_centre.py
```

## Understanding the Interface

### Project Matrix

The control centre displays a matrix showing all discovered projects and their status:

```
┌──────────────────────────────────────────────────────────────────────────┐
│ #  │ Project Name    │ Capture │ Decode │ Export │ Align │ Final │ Flags │
├──────────────────────────────────────────────────────────────────────────┤
│ 1  │ MovieNight1985  │   OK    │ READY  │   -    │   -   │   -   │       │
│ 2  │ WeddingTape     │   OK    │ 45.2%  │   -    │   -   │   -   │       │
│ 3  │ HomeMovies      │   OK    │   OK   │  OK    │ READY │   -   │  [X]  │
└──────────────────────────────────────────────────────────────────────────┘
```

### Status Indicators

| Status | Meaning |
|--------|---------|
| **-** | Step not available (dependencies not met) |
| **READY** | Step can be started |
| **XX.X%** | Step in progress with percentage |
| **OK** | Step completed successfully |
| **FAIL** | Step failed (check logs) |
| **[X]** | Project has custom flags configured |

## Commands

### Starting Jobs

Type a project number followed by a letter to start a job:

| Command | Action |
|---------|--------|
| `1D` | Start **D**ecode for project 1 |
| `1E` | Start **E**xport for project 1 |
| `1A` | Start **A**udio alignment for project 1 |
| `1F` | Start **F**inal mux for project 1 |
| `1X` | Open project flags/settings dialog |

### Global Commands

| Key | Action |
|-----|--------|
| `H` | Show help |
| `R` | Refresh display |
| `Q` | Quit to main menu |

### Job Management

| Command | Action |
|---------|--------|
| `clean 1e` | Clean stuck export job for project 1 |
| `force 1d` | Force restart decode for project 1 |
| `cancel 1d` | Cancel running decode for project 1 |

## Project Settings Dialog (X)

Pressing `X` on a project opens a multi-page settings dialog:

### Page 1: Decode Flags

Configure options for the vhs-decode step:

| Flag | Description |
|------|-------------|
| Skip chroma | Skip chroma decoding (for B&W sources) |
| High boost | Apply high frequency boost filter |
| No dropout detect | Disable dropout detection |

### Page 2: Export Flags

Configure options for the tbc-video-export step:

| Flag | Description |
|------|-------------|
| Luma only | Output B&W video only |
| Letterbox | Add letterboxing |
| **Reverse field order** | Reverse field order (see below) |
| Force B&W | Force black & white output |
| No dropout correction | Disable dropout correction |
| Odd field first | TFF output mode |

### Page 3: Segment Configuration

Configure partial decode for testing (see [[Segment Mode]]):

| Preset | Description |
|--------|-------------|
| First 30 seconds | Quick test |
| First 1 minute | Short test |
| First 2 minutes | Standard test |
| First 5 minutes | Extended test |
| Custom | Enter your own time range |
| Clear | Remove segment configuration |

## Automatic Features

### PAL/NTSC Auto-Detection

The video standard (PAL or NTSC) is **automatically detected** from the capture metadata. You don't need to configure this manually - the correct frame rate and processing parameters are applied automatically.

### Reverse Field Order Handling

When you enable the "Reverse field order" export flag, the toolkit automatically:

1. Runs `ld-dropout-correct --reverse` on the TBC file first
2. Creates a temporary corrected TBC file
3. Runs tbc-video-export with `--reverse --no-dropout-correct`
4. Cleans up temporary files after export

This is necessary because tbc-video-export's `--reverse` flag requires `--no-dropout-correct` to be set. The toolkit handles this automatically - just enable the flag and it works.

### Progress Tracking

Running jobs display real-time progress including:
- Current frame / Total frames
- Processing FPS
- Estimated time remaining (ETA)

Progress is calculated accurately even when using [[Segment Mode]] - the ETA reflects the segment length, not the full file.

## Workflow Dependencies

Jobs have dependencies that must be satisfied before they can run:

```
CAPTURE
    └── DECODE
            └── COMPRESS (optional)
                    └── EXPORT
                            └── FINAL ← requires EXPORT + ALIGN

CAPTURE (audio)
    └── ALIGN ────────────────────────┘
```

- **Decode** requires capture files (.lds + .json)
- **Export** requires decode output (.tbc + .tbc.json)
- **Align** requires audio file (.flac) and TBC metadata (.tbc.json)
- **Final** requires both export output and aligned audio

## Tips

1. **Test first** - Use [[Segment Mode]] to test a 2-minute segment before committing to a full decode
2. **Check flags** - Projects with `[X]` in the Flags column have custom settings
3. **Monitor progress** - The display auto-refreshes to show job progress
4. **Parallel jobs** - Multiple jobs can run simultaneously based on your thread settings
5. **Clean stuck jobs** - Use the `clean` command if a job appears stuck after a restart
