# Audio Synchronisation

Audio synchronisation is the core innovation of the DDD Capture Toolkit. This page explains how the sync system works and how to get the best results.

## The Problem

The Domesday Duplicator captures RF video from VHS tapes, but audio must be captured separately. This creates three major sync issues:

### 1. Different Start Times

RF capture and audio capture are started by different processes, possibly on different hardware. Even milliseconds of difference creates noticeable sync issues.

### 2. Clock Drift

RF and audio use independent clocks. Over a 2-hour tape, even tiny clock differences accumulate into seconds of drift.

### 3. VCR Speed Variation

Your VCR doesn't play at exactly 25fps (PAL) or 29.97fps (NTSC). It might be 25.0001fps, causing audio to slowly drift throughout playback.

## The Solution

The toolkit uses a three-part solution:

```
┌─────────────────────────────────────────────────────────────────┐
│                     AUDIO SYNC PIPELINE                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Clockgen Lite        Synchronises capture clocks            │
│         ↓                                                       │
│  2. Offset Calculation   Measures start time difference         │
│         ↓                                                       │
│  3. VhsDecodeAutoAlign   Compensates for VCR speed variation   │
│         ↓                                                       │
│  PERFECTLY SYNCED AUDIO                                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Part 1: Clockgen Lite

[Clockgen Lite](https://github.com/namazso/cxadc-clockgen-mod) is a hardware modification that clocks both the Domesday Duplicator and your audio ADC from the same master clock source.

**Benefits:**
- Sample-level synchronisation
- No clock drift between RF and audio
- Wow and flutter captured identically in both streams

### Part 2: Initial Offset Calculation

Even with synchronised clocks, the two capture processes start at slightly different times. The toolkit measures this offset through:

- Precision timing measurement between captures
- Hardware-specific calibration
- Automatic application during final muxing

### Part 3: VhsDecodeAutoAudioAlign

[VhsDecodeAutoAudioAlign](https://gitlab.com/wolfre/vhs-decode-auto-audio-align) by Rene Wolf handles VCR speed compensation:

**How it works:**

1. Reads actual field timing from `.tbc.json` (produced by vhs-decode)
2. Calculates exactly where each video field occurs in time
3. Time-stretches/compresses audio to match actual video field boundaries
4. Handles dropped fields (tape damage) by skipping corresponding audio

**The maths:**

```
Output sample 10000 → maps to input sample 9998.7 (via timing projection)
```

Nearest-neighbour interpolation is used. Speed differences are tiny, so sample skipping/duplication is rare and inaudible.

## Using Audio Alignment

### Prerequisites

For audio alignment to work, you need:

1. **Audio file** - `.flac` captured alongside RF
2. **TBC JSON** - `.tbc.json` produced by vhs-decode decode step

### Starting Alignment

In the [[Workflow Control Centre]], after decode is complete:

```
1A    # Start audio alignment for project 1
```

### What Happens

1. The alignment tool reads the `.tbc.json` for timing data
2. It reads your captured `.flac` audio
3. It stretches/compresses audio to match video timing
4. Outputs `_aligned.wav` file

### Final Muxing

After both export and alignment are complete:

```
1F    # Create final muxed output
```

This combines:
- `ProjectName_ffv1.mkv` - Video from export
- `ProjectName_aligned.wav` - Synchronised audio

Into:
- `ProjectName_final.mkv` - Final output with synced audio

## Alignment Without Clockgen Lite

If you don't have the Clockgen Lite modification, audio sync is still possible but requires more manual work:

1. **Capture** audio via a separate recorder
2. **Manual offset** - Determine start offset by comparing audio/video
3. **VhsDecodeAutoAudioAlign** - Still handles speed compensation
4. **Manual verification** - May need adjustment

Results won't be as perfect as with Clockgen Lite, but are still much better than no alignment.

## Troubleshooting Audio Sync

### Audio is offset but consistent

The initial offset calculation may be wrong. Try adjusting the offset in your configuration.

### Audio drifts over time

This indicates clock drift between RF and audio capture. Clockgen Lite eliminates this. Without it, VhsDecodeAutoAudioAlign does its best but results may vary.

### Sync jumps at certain points

This usually indicates dropped fields from tape damage. The alignment tool handles this automatically, but severe damage may cause audible artifacts.

### No timing data

If alignment fails with "no timing data", ensure vhs-decode completed successfully and produced a valid `.tbc.json` file.

## Technical Details

### File Dependencies

```
CAPTURE
├── ProjectName.lds      # RF capture
├── ProjectName.flac     # Audio capture
└── ProjectName.json     # Capture metadata

DECODE
├── ProjectName.tbc      # Time base corrected video
└── ProjectName.tbc.json # TBC metadata with field timing ← Required for alignment

ALIGN
└── ProjectName_aligned.wav  # Synchronised audio output
```

### The `.tbc.json` File

This file contains per-field timing information that makes precision alignment possible:

```json
{
  "videoParameters": {
    "system": "PAL",
    "fieldWidth": 1135,
    "fieldHeight": 313
  },
  "fields": [
    {"diskLoc": 0, "fieldNo": 0, "fileLoc": 0, "isFirstField": true},
    {"diskLoc": 40000, "fieldNo": 1, "fileLoc": 40000, "isFirstField": false},
    ...
  ]
}
```

The `fields` array maps each video field to its exact position in the RF capture, enabling sample-accurate audio alignment.

## Best Practices

1. **Use Clockgen Lite** - The best results require synchronised capture clocks
2. **Capture together** - Always capture RF and audio from the same playback
3. **Verify TBC JSON** - Ensure decode completed successfully before alignment
4. **Check the result** - Watch a segment of the final output to verify sync
5. **Keep originals** - Keep your original `.flac` in case you need to re-align
