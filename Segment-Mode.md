# Segment Mode

Segment mode allows you to decode only a portion of your capture file. This is invaluable for testing your settings before committing to a full multi-hour decode.

## Why Use Segment Mode?

A typical VHS capture can take 4-8+ hours to decode. Segment mode lets you:

- **Test quickly** - Decode just 2 minutes in ~5 minutes instead of hours
- **Verify settings** - Check if your flags produce the expected output
- **Identify issues early** - Catch problems before wasting hours on a bad decode
- **Iterate rapidly** - Try different flag combinations quickly

## Accessing Segment Mode

In the [[Workflow Control Centre]]:

1. Type the project number followed by `X` (e.g., `1X`)
2. Navigate to **Page 3** - Segment Configuration
3. Select a preset or enter a custom time range

## Available Presets

| Preset | Duration | Use Case |
|--------|----------|----------|
| **First 30 seconds** | 30s | Ultra-quick sanity check |
| **First 1 minute** | 1m | Quick quality check |
| **First 2 minutes** | 2m | Standard test (recommended) |
| **First 5 minutes** | 5m | Extended test with more content |
| **Custom** | Variable | Enter your own start time and duration |
| **Clear** | - | Remove segment configuration |

## Custom Time Range

When selecting "Custom", you can enter:

- **Start time** - Where to begin (MM:SS or HH:MM:SS format)
- **Duration** - How long to decode (MM:SS or HH:MM:SS format)

Example: To decode 3 minutes starting at the 10-minute mark:
- Start time: `10:00`
- Duration: `03:00`

## PAL/NTSC Automatic Handling

Segment mode automatically calculates the correct frame numbers based on the detected video standard:

| Standard | Frame Rate | 2 Minutes = |
|----------|------------|-------------|
| **PAL** | 25 fps | 3,000 frames |
| **NTSC** | 29.97 fps | 3,596 frames |

You enter times in MM:SS format and the toolkit converts to frames automatically.

## Visual Indicator

When segment mode is active, you'll see a warning indicator in the Workflow Control Centre showing:

- Segment mode is **ON**
- Time range being decoded
- Frame range for your video standard

## Progress and ETA

When segment mode is active, the progress display and ETA calculations reflect the **segment length**, not the full file:

- A 2-minute segment shows 100% when 3,000 frames (PAL) are complete
- ETA is calculated based on the segment, so it accurately reflects actual time remaining

## Workflow with Segment Mode

1. **Enable segment mode** - Set to "First 2 minutes" for testing
2. **Configure flags** - Set any decode/export flags you want to test
3. **Run decode** - Decodes only the segment
4. **Run export** - Exports only the decoded segment
5. **Review output** - Check the resulting video
6. **Adjust if needed** - Change flags and repeat
7. **Disable segment mode** - Clear the configuration
8. **Run full decode** - Process the entire capture

## Important Notes

### Segment Applies to Decode Only

Segment mode affects the **decode step** only. The export step processes whatever TBC file exists - if you decoded a segment, the TBC only contains that segment, so export naturally processes just that portion.

### Output Files

Segment mode produces standard output files:
- `ProjectName.tbc` - Contains only the decoded segment
- `ProjectName.tbc.json` - Metadata for the segment
- `ProjectName_ffv1.mkv` - Video of just the segment

### Clear Before Full Decode

**Always clear segment mode before running a full decode!** If you forget, you'll only decode a small portion of your tape.

The warning indicator helps remind you when segment mode is active.

## Configuration Storage

Segment configuration is stored in `config/capture_segment.json`:

```json
{
  "enabled": true,
  "segment_type": "time_range",
  "start_time": "00:00",
  "duration": "02:00",
  "end_time": "02:00",
  "start_frame_pal": 0,
  "frame_count_pal": 3000,
  "start_frame_ntsc": 0,
  "frame_count_ntsc": 3596,
  "description": "First 2 minutes"
}
```

## Tips

1. **2 minutes is the sweet spot** - Long enough to see quality, short enough to iterate quickly
2. **Test flags with segments** - Always test [[Project Flags]] on a segment first
3. **Check the indicator** - Don't forget to clear segment mode before full decode
4. **Different sections** - Use custom time to test problematic sections mid-tape
5. **Audio alignment** - Segment mode doesn't affect audio alignment (it uses the full audio file)
