# DDD Capture Toolkit Wiki

**A full VHS-decode workflow control centre — capture, decode, compress, export, validate, archive.**

What started as a fix for the audio-sync problem on Domesday Duplicator captures has grown into a general-purpose batch workflow system for the whole VHS-decode pipeline. If you can produce a `.lds`/`.ldf` (with or without DdD hardware), the toolkit will queue, prioritise, validate and archive the rest of the work for you.

## What it does

- **Batch and auto-queuing of pipeline jobs** — queue up every decode, compress, export and final-mux you have, walk away. The scheduler runs them in the right order with hardware-aware concurrency. Given enough disk space it can keep going overnight without intervention.
- **CPU-aware scheduling** — concurrent decodes are pinned to disjoint L3 cache groups (CCDs on AMD, P/E clusters on Intel), with a configurable cap so the (N+1)th decode doesn't fight the others for cache. Other CPU-heavy jobs are dynamically re-affined to stay off the decode cores. See [[Prioritisation and Queuing]].
- **Three-tier compress validation** — structural check, end-to-end FLAC integrity, and a manual round-trip comparison against the source `.lds`. On a passing round-trip you get a `.ldf.verified` sidecar — the gate for deleting the source. See [[Compress Validation]].
- **Automatic content hashing** — every pipeline output's SHA-256 is recorded in a per-project `_validation.log`; the matrix surfaces `HASHING`, `VALIDATED`, `STALE`, `INVALID` states per step. See [[Checksums and Verification]].
- **Live, exact progress** — the matrix shows percent / MB/s / ETA per running job. Compress progress is computed from the kernel-side input-offset (Linux `/proc`, macOS `libproc`), not estimated from compression ratio. See [[Progress Reporting]].
- **Audio sync** — the original feature: synchronised capture with Clockgen Lite plus automatic drift compensation and VCR speed correction. Still here, still works, no longer the whole story. See [[Audio Synchronisation]].

## Quick Navigation

| Page | Description |
|------|-------------|
| [[Getting Started]] | Installation and first-time setup |
| [[Pipeline Overview]] | End-to-end view from capture to final mux |
| [[Workflow Control Centre]] | The main interface |
| [[Project Flags]] | Per-project decode and export options |
| [[Segment Mode]] | Testing with partial decodes |
| [[Audio Synchronisation]] | How audio sync works |
| [[VHS Timecode Calibration]] | V2 timecode system for precise A/V sync |
| [[Compress Validation]] | Three-tier safety check before deleting `.lds` masters |
| [[Checksums and Verification]] | Automatic hashing and integrity log |
| [[Prioritisation and Queuing]] | Job scheduling, decode cap, CPU pinning |
| [[Progress Reporting]] | How progress bars / ETA are computed per step |
| [[Troubleshooting]] | Common issues and solutions |

## Basic workflow

1. **Capture** — menu option 1 (synchronised RF + audio via Clockgen Lite, or bring your own `.lds`).
2. **Configure** — menu option 4 to set capture directory.
3. **Process** — menu option 2 opens the Workflow Control Centre.
4. **Per-project flags** — press `X` on a project to set decode / export options (optional).
5. **Run the steps** — type `1D` (decode), `1M` (compress), `1E` (export), `1A` (align), `1F` (final), or just queue them all and walk away.
6. **Validate** — `1mv` runs the full `.ldf` round-trip check; on PASS a `.ldf.verified` sidecar is written next to the master.

The Workflow Control Centre handles the order automatically — you can queue everything at once and the scheduler resolves dependencies and concurrency limits as jobs progress.

## Performance and packaging

The toolkit supports two build modes:

- **Compile from source** (the default in `setup.sh`) — builds key tools like ffmpeg from source with the codec set this pipeline actually needs. The ffmpeg case is a notable improvement: distro ffmpeg is typically built for "everything plus the kitchen sink" and is slower in the configurations this toolkit uses. A purpose-built one shows real fps gains on `tbc-export` and `final-mux`.
- **System packages** — skip the compile step and use whatever your distro ships. Quicker to set up, but expect lower throughput on the ffmpeg-bound steps.

You can also tune scheduling — the [[Prioritisation and Queuing]] page covers the configurable concurrent-decode cap and how to give other work CPU headroom.

## Platform support

| Platform | Status |
|---|---|
| Fedora (Linux) | First-class — the development and primary-test environment. Includes exact `/proc`-based compress progress and full CPU-affinity pinning. |
| macOS | Groundwork in place — `environment-macos.yml`, platform detection, and an exact-progress path via `libproc`. Needs real-hardware testing; the code structure is verified against Apple's `<sys/proc_info.h>` headers but the path hasn't been exercised on a real Mac yet. **Testers welcome.** |
| Windows | Groundwork in place — `environment-windows.yml` and platform conditionals throughout. Exact compress progress falls back to the output-bytes estimate (the native NT path requires admin and isn't built). **Testers welcome.** |

If you run it on macOS or Windows and something doesn't work, please open an issue — the failure modes will be the most informative input we can get.

## The audio-sync problem (original use case)

The Domesday Duplicator captures RF video but not audio. That originally created a thorny set of sync issues:

- Two separate capture processes, started at slightly different moments.
- Independent clocks that drift apart over the length of a tape.
- VCRs that don't actually play at exactly 25 or 29.97 fps.

The toolkit solves these via synchronised capture with Clockgen Lite, automatic offset measurement, and VCR-speed compensation. If that's what brought you here, head straight to [[Audio Synchronisation]] and [[VHS Timecode Calibration]].

## Supported formats

| Format | Support |
|--------|---------|
| **PAL** | Full (25 fps), auto-detected |
| **NTSC** | Full (29.97 fps), auto-detected |
| **SP / LP / EP** | All tape speeds |
| **Colour** | Full chroma processing |
| **B&W** | Luma-only mode available |

## Credits

- [vhs-decode](https://github.com/oyvindln/vhs-decode) — VHS RF decoding
- [ld-decode](https://github.com/happycube/ld-decode) — LaserDisc / VHS decoding foundation
- [tbc-video-export](https://github.com/JuniorIsAJitterbug/tbc-video-export) — TBC to video conversion
- [Domesday Duplicator](https://github.com/simoninns/DomesdayDuplicator) — RF capture hardware
- [VhsDecodeAutoAudioAlign](https://gitlab.com/wolfre/vhs-decode-auto-audio-align) — Audio drift compensation by Rene Wolf
- [Clockgen Lite](https://github.com/namazso/cxadc-clockgen-mod) — Clock synchronisation mod
