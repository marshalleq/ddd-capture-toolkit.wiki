# Pipeline Overview

End-to-end view of how a VHS tape becomes a final muxed video, what files exist at each stage, and which sample/frame rates are in play.

## The Full Pipeline

```mermaid
flowchart TD
    subgraph capture ["1. Capture (parallel processes)"]
        DDD["DomesdayDuplicator<br/>FX3 RF capture<br/>40 MHz × 10-bit ≈ 50 MB/s"]
        SOX["sox via clockgen-Lite<br/>linear audio<br/>78125 Hz · 24-bit · 3 ch"]
    end

    DDD --> LDS[(".lds<br/>raw 10-bit RF")]
    SOX --> FLAC[(".flac<br/>master audio<br/>78125 Hz")]
    DDD --> CAPJSON[(".json<br/>capture metadata")]

    LDS --> DECODE
    subgraph decode ["2. Decode"]
        DECODE["vhs-decode<br/>~real-time per core"]
    end
    DECODE --> TBC[(".tbc + .tbc.chroma")]
    DECODE --> TBCJSON[(".tbc.json<br/>per-field RF timing")]

    TBC --> EXPORT
    TBCJSON --> EXPORT
    subgraph export ["3. Export"]
        EXPORT["tbc-video-export<br/>ffmpeg-driven, FFV1 encode"]
    end
    EXPORT --> FFV1[("_ffv1.mkv<br/>FFV1 lossless<br/>video only")]

    FLAC --> ALIGN
    TBCJSON --> ALIGN
    subgraph align ["4. Align"]
        ALIGN["VhsDecodeAutoAudioAlign<br/>via Mono · operates at 78125 Hz<br/>corrects VCR speed wobble against field timing"]
    end
    ALIGN --> ALIGNED[("_aligned.flac<br/>78125 Hz<br/>alignment-corrected")]

    FFV1 --> MUX
    ALIGNED --> MUX
    subgraph mux ["5. Final mux"]
        MUX["ffmpeg<br/>video stream-copy<br/>+ audio resample via soxr<br/>+ audio re-encode"]
    end
    MUX --> FINAL[("_final.mkv<br/>96 kHz FLAC audio<br/>(rate/format configurable)")]
```

## What Each Step Produces

| Step | Output files | Rate / encoding |
|------|-------------|-----------------|
| **Capture** | `<name>.lds`, `<name>.flac`, `<name>.json` | RF: 40 MHz 10-bit · Audio: 78125 Hz 24-bit |
| **Decode** | `<name>.tbc`, `<name>.tbc.chroma`, `<name>.tbc.json` | Per-field timing data |
| **Export** | `<name>_ffv1.mkv` | FFV1 lossless video; no audio |
| **Align** | `<name>_aligned.flac` | 78125 Hz · alignment-corrected against TBC field timing |
| **Final mux** | `<name>_final.mkv` | Video copied · audio resampled (default 96 kHz FLAC) |

## Where Sample-Rate Conversion Happens

A common point of confusion: the audio is captured at the clockgen-Lite native rate of **78125 Hz**, which most NLEs (DaVinci Resolve, etc.) do not accept. Conversion to a standard rate (default **96000 Hz**) happens **only in the final-mux step** — every earlier stage operates at 78125 Hz natively.

This deliberate ordering matters because:

- **Align** does sample-by-sample mapping against per-field RF sample positions in `.tbc.json` (which are in 40 MHz RF units). Its math is built around the source 78125 Hz rate. Resampling before align would either break the math or require updating the `--stream-sample-rate-hz` parameter and double-resampling.
- **The `.flac` master is never modified.** It stays at 78125 Hz on disk forever, so you always have the highest-fidelity source if you need to re-process.
- **Only one resample happens in the whole pipeline** — at the final-mux boundary, using `aresample=resampler=soxr:precision=33:osf=s32` for archival-quality conversion on the non-integer ratio.

See [[Audio Synchronisation]] for full detail on the resample configuration.

## Per-Step Time Cost (Rough)

| Step | Cost (relative to tape length) |
|------|-------------------------------|
| Capture | 1× (real-time — the tape plays through) |
| Decode | ~1× per CPU core (parallelisable; usually the slow step) |
| Export | ~0.5× (ffmpeg + tbc-video-export) |
| Align | < 0.05× (fast; mostly I/O) |
| Final mux | < 0.05× (video stream-copy + audio re-encode) |

So if you've already done the slow Decode + Export, re-running Align + Mux to apply new audio settings (e.g. change resample rate) is cheap. See [[Audio Synchronisation]] for the "upgrade an old capture to standard sample rate" workflow.

## Where Each Step is Triggered

In the [[Workflow Control Centre]]:

```
1D    # Decode project 1     (slow)
1E    # Export project 1     (medium)
1A    # Align project 1      (fast)
1F    # Final mux project 1  (fast)
```

The Capture step is started from the main menu's option 1 (not the Workflow Control Centre), since it requires interactive control of the VCR.

## Common Failure Points

- **Sequence number mismatch** during capture → host couldn't drain FX3 data fast enough. See [[Troubleshooting]].
- **`sox WARN alsa: over-run`** during capture → ALSA samples dropped. Indicates scheduling or USB controller contention.
- **Drift between audio and video in `_final.mkv`** → check the duration math on `.flac` vs `.lds` before suspecting alignment; usually a capture-side issue.
- **Editor (Resolve etc.) refuses to load audio** → was captured at 78125 Hz; either re-run align+mux with current defaults or check that `default_audio_resample_rate` in `config.json` is set to a standard rate.

## Related Pages

- [[Audio Synchronisation]] — Deep-dive on the align step + resample workflow
- [[VHS Timecode Calibration]] — How `audio_delay` (the capture-time offset) is measured
- [[Project Flags]] — Per-project overrides for decode / export / audio output settings
- [[Segment Mode]] — Test the pipeline on a 10-second slice instead of a whole tape
- [[Workflow Control Centre]] — The interactive UI for running steps 2–5
