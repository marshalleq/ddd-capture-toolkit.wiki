# DDD Capture Toolkit Wiki

**Finally, proper audio sync for Domesday Duplicator VHS captures.**

The DDD Capture Toolkit is a complete VHS archival workflow system that combines the Domesday Duplicator hardware with automated workflow management. It provides a full pipeline from VHS RF capture through to final muxed video output, featuring automated audio/video synchronisation, job queue management, and a rich terminal-based control interface.

## Key Features

- **Automated A/V Synchronisation** - Solves the audio drift problem that has plagued DdD users
- **Complete Workflow Pipeline** - From RF capture to final muxed output
- **Automatic PAL/NTSC Detection** - Video standard is auto-detected from capture metadata
- **Per-Project Flags** - Configure decode and export options for each project
- **Automatic Reverse Field Order Handling** - Pre-processes TBC with dropout correction automatically
- **Segment Mode** - Test your workflow on short segments before full decode
- **Job Queue** - Parallel processing with real-time progress and ETA
- **Interactive UI** - Rich terminal-based control centre

## Quick Navigation

| Page | Description |
|------|-------------|
| [[Getting Started]] | Installation and first-time setup |
| [[Pipeline Overview]] | End-to-end view of the capture-to-final-mux process |
| [[Workflow Control Centre]] | Using the main workflow interface |
| [[Project Flags]] | Per-project decode and export options |
| [[Segment Mode]] | Testing with partial decodes |
| [[Audio Synchronisation]] | How audio sync works |
| [[VHS Timecode Calibration]] | V2 timecode system for precise A/V sync |
| [[Troubleshooting]] | Common issues and solutions |

## The Problem This Solves

The Domesday Duplicator captures stunning RF video from VHS tapes, but it doesn't capture audio at the same time. This creates:

- **Two separate processes** - RF and audio captured by different hardware
- **Different start times** - No way to trigger both captures at exactly the same moment
- **Clock drift** - Independent clocks slowly drift apart over the length of a tape
- **VCR speed variation** - Your VCR doesn't play at exactly 50fps (PAL) or 59.97fps (NTSC)

This toolkit solves all of these problems through synchronised capture with Clockgen Lite, automatic offset calculation, and VCR speed compensation.

## Basic Workflow

1. **Capture** - Use menu option 1 to capture video and audio
2. **Configure** - Use menu option 4 to set where your capture files are located
3. **Process** - Use menu option 2 to open the Workflow Control Centre
4. **Configure flags** - Press `X` on a project to set decode/export options (optional)
5. **Decode** - Type project number + `D` (e.g., `1D`) to start decode
6. **Export** - Type project number + `E` to export TBC to video
7. **Align** - Type project number + `A` to align audio
8. **Final** - Type project number + `F` to mux audio and video

## Supported Formats

| Format | Support |
|--------|---------|
| **PAL** | Full support (25fps) |
| **NTSC** | Full support (29.97fps) |
| **SP/LP/EP** | All tape speeds supported |
| **Colour** | Full colour processing |
| **B&W** | Luma-only mode available |

## Credits

- [vhs-decode](https://github.com/oyvindln/vhs-decode) - VHS RF decoding
- [ld-decode](https://github.com/happycube/ld-decode) - LaserDisc/VHS decoding foundation
- [tbc-video-export](https://github.com/JuniorIsAJitterbug/tbc-video-export) - TBC to video conversion
- [Domesday Duplicator](https://github.com/simoninns/DomesdayDuplicator) - RF capture hardware
- [VhsDecodeAutoAudioAlign](https://gitlab.com/wolfre/vhs-decode-auto-audio-align) - Audio drift compensation by Rene Wolf
- [Clockgen Lite](https://github.com/namazso/cxadc-clockgen-mod) - Clock synchronisation mod
