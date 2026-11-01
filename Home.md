# DDD Capture Toolkit — An archival workflow for VHS-Decode and Domesday Duplicator

**Capture, decode, export, align, archive.** Built for archivists who want true archival masters of their tapes and work through large batches of them.

The toolkit grew out of a fix for the Domesday Duplicator (DdD) audio-sync problem, and that is still a main reason to use it: recording the DdD's RF alongside Clockgen Lite audio so the two stay in sync needs it. It has since become a general-purpose batch workflow system for the **VHS-Decode** family of decoders. It captures, decodes, exports, aligns the audio and muxes the result, and it keeps the books on every file along the way. It is for archivists who want true archival masters of their tapes and who work through large batches of them.

Capture and decode programs are **pluggable backends**. The toolkit controls each through the same set of options (the job queue, per-project flags, CPU scheduling, progress and checks), so a new version of a supported program generally works with no changes, and a new capture or decode program needs only one small backend. Today it supports the upstream Domesday Duplicator app (`ddd-gui`) for capture, and `tape-decode` (the Rust decoder) or `vhs-decode` for decoding, each compiled for your CPU or as a prebuilt binary. See [[Architecture]].

## What it does

- **Domesday Duplicator audio sync** — the original reason for the project, and still a main one: synchronised capture of the RF and the Clockgen Lite audio (Clockgen Lite is required), automatic offset measurement, and VCR speed compensation. CLI control of the DdD software (added as part of this project) makes the synchronisation possible at all.
- **Pluggable capture and decode backends** — the capture program and the decoder are chosen in config, each controlled through the same set of options, so new versions of supported programs generally just work, and new programs need one small backend. Each is installed compiled for your CPU or as a prebuilt binary. See the Architecture page in the wiki.
- **Batch and auto-queuing of pipeline jobs** — queue every decode, compress, export and final-mux you have, walk away. The scheduler runs them in the right order with hardware-aware concurrency.
- **CPU-aware scheduling** — concurrent VHS-Decode jobs are pinned to disjoint L3 cache groups (CCDs on AMD, P/E clusters on Intel) so they don't fight for cache. Other CPU-heavy jobs are dynamically kept off the decode cores. See [[Prioritisation and Queuing]].
- **Live, exact progress** — the matrix shows percent / MB/s / ETA per running job. Compress progress is computed from the kernel-side input-offset (Linux `/proc`, macOS `libproc`), not estimated from compression ratio. See [[Progress Reporting]].
- **Three-tier compress validation** — structural seek check, end-to-end FLAC integrity, and a sample-count round-trip against the source `.lds`. On PASS, writes a `.ldf.validated` sidecar — the gate before you delete an original RF master. See [[Compress Validation]].
- **Automatic content hashing** — every pipeline output's SHA-256 is recorded in a per-project `_validation.log` and dropped next to the file as a portable `.sha256` sidecar (`sha256sum -c` compatible). The matrix surfaces `HASHING`, `VALIDATED`, `TOUCHED`, `CHANGED`, `INVALID` states per step so file changes are spotted immediately, and a `check N` re-hash self-heals a benign `TOUCHED` (mtime-bumped copy roundtrip) back to `VALIDATED`. See [[Checksums and Verification]].
- **Non-destructive archive staging** — one command (`stage N`) moves intermediate files into a subfolder, leaving only the archive set at the top level. Reversible via `unstage N`. See [[Workflow Control Centre]].

## Quick Navigation

| Page | Description |
|------|-------------|
| [[Quick Start]] | From install to a decoded tape, on one page |
| [[Getting Started]] | Installation and first-time setup |
| [[Benchmarking]] | Measure the decoders on your own machine |
| [[Decoders]] | tape-decode and vhs-decode: choosing, installing, speed |
| [[Architecture]] | How the parts fit: capture and decoder backends, compiled or binary installs |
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

1. **Capture** — menu option 1 (synchronised RF + audio via Clockgen Lite). Old `.lds` / `.ldf` captures can be converted with `convert_to_flac.py` (see [[Decoders]]).
2. **Configure** — menu option 4 to set capture directory.
3. **Process** — menu option 2 opens the Workflow Control Centre.
4. **Per-project flags** — press `X` on a project to set decode / export options (optional).
5. **Run the steps** — type `1D` (decode), `1M` (compress), `1E` (export), `1A` (align), `1F` (final), or just queue them all and walk away.
6. **Validate** — `1mv` runs the full `.ldf` round-trip check; on PASS a `.ldf.validated` sidecar is written next to the master.

The Workflow Control Centre handles the order automatically — you can queue everything at once and the scheduler resolves dependencies and concurrency limits as jobs progress.

## Performance and packaging

`./setup.sh` has two modes:

- **Easy mode** (the default) installs prebuilt programs and is ready in about five minutes.
- **Performance mode** (`./setup.sh --performance`) compiles the decoder for your CPU, which takes 30 to 60 minutes and makes decoding up to about twice as fast.

The measured speeds, for every build on several machines, are on the [[Decoders]] page, and [[Benchmarking]] shows how to measure your own. You can also tune scheduling: the [[Prioritisation and Queuing]] page covers the configurable concurrent-decode cap and how to give other work CPU headroom.

## Platform support

| Platform | Status |
|---|---|
| Linux (Fedora) | First-class, and the primary test platform. Includes exact `/proc`-based compress progress and full CPU-affinity pinning. |
| macOS | First-class. Decoding with both `tape-decode` and `vhs-decode`, the export, and the [[Benchmarking]] tool are verified on an Apple M1 Pro and an M2. **Capturing on a Mac is not tested yet.** `./setup.sh --performance` builds both decoders for the Mac but has not been run end to end on one; easy mode has no prebuilt `tape-decode` for macOS, so use performance mode (or set `decoder_backend` to `vhs-decode`). Macs cannot pin a decode to cores, so the scheduler runs them unpinned. |
| Windows | Groundwork in place: `environment-windows.yml` and platform conditionals throughout. Exact compress progress falls back to the output-bytes estimate. **Testers welcome.** |

If you run it on Windows, or capture on macOS, and something doesn't work, please open an issue — the failure modes will be the most informative input we can get.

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
