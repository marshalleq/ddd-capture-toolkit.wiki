# Decoders

The toolkit turns an RF capture into `.tbc` files with one of two decoders. You choose which, and the
toolkit uses exactly that one. If it is missing or cannot read the capture, the job fails with a message
saying why; the other decoder is never tried in its place.

| Decoder | What it is | Source |
|---|---|---|
| `tape-decode` (default) | A Rust port of vhs-decode | [namazso/tape-decode-rs](https://github.com/namazso/tape-decode-rs) |
| `vhs-decode` | The upstream Python decoder | [oyvindln/vhs-decode](https://github.com/oyvindln/vhs-decode) |

## Choosing

Set `decoder_backend` in `config/config.json`:

```json
"decoder_backend": "tape-decode"
```

The value is `tape-decode` or `vhs-decode`. It applies to decode jobs in the queue and to the calibration
decode. `python3 check_dependencies.py` reports whether the chosen decoder is installed.

## Installing

`./setup.sh` installs both, in both modes. Run it again whenever you update the toolkit.

- **Easy mode** takes the newest `tape-decode` release binary, built for the highest x86-64 level your
  CPU supports. That release is older than the current source, so it is about half the speed (9.9 fps
  against 22.9 on the same ten minutes of a real capture, on a Ryzen 9 9950X3D).
- **Performance mode** fetches the current source and compiles it for your CPU. This is the fast one.

## Speed

Measured on a real 52 minute PAL capture (a Kirby instructional video, 77,916 frames), four cores or threads per
decode. Whole capture, `tape-decode` compiled for the CPU:

| Machine | Frames/s | One hour of tape |
|---|---|---|
| Ryzen 9 9950X3D | 30.0 | 50 minutes |
| Apple M1 Pro | 19.9 | 75 minutes |
| Ryzen 7 5800X | 15.9 | 94 minutes |
| Apple M2 (Air) | 15.6 | 96 minutes |

**Speed depends on the tape.** Every machine decoded minutes 5 to 15 of that capture 1.6 to 1.9 times faster than
minutes 30 to 40. The two stretches were recorded at different times (the top cover of the Duplicator's case was off for the
first twenty minutes), so this does not show which of the two causes it. Compare tapes only by decoding the same
section. The builds below all decode minutes 30 to 40, the slower stretch, so read them as a cautious figure.

| Build (frames per second, higher is faster) | Ryzen 9 9950X3D | Ryzen 7 5800X | Apple M1 Pro | Apple M2 (Air) |
|---|---|---|---|---|
| **tape-decode**, compiled for the CPU | **22.9** | **12.8** | **15.4** | **12.1** |
| tape-decode, easy-mode release (best x86-64 build for the CPU) | 9.9 | 6.4 | not built | not built |
| tape-decode, generic build (no CPU-specific instructions) | 9.1 | 6.7 | 9.1 | 7.4 |
| vhs-decode v0.4.0, compiled | 9.2 | 5.2 | 6.1 | not tried |
| vhs-decode March 2026, compiled, reading `.lds` | 13.0 | 7.2 | 7.6 | not tried |

- Compiled `tape-decode` is **2.0 to 2.3 times faster than the easy-mode release** and about **2.5 times faster
  than `vhs-decode` v0.4.0** on every machine.
- The CPU-specific instructions are worth 1.6 to 2.5 times (compiled against generic). The rest of the gap to the
  release is that it is older than the current source.
- `vhs-decode` v0.4.0 is 15 to 30 percent slower than the March 2026 build on every machine (both reading `.lds`).
- The `tape-decode` easy-mode release holds about 5 GB of memory on Linux; the compiled build about 0.7 GB.
- Peak memory on the Macs reads 5 to 10 GB for the same decode. That is how macOS counts a process, and we have
  not looked into it further.

**Cores.** `tape-decode` stops getting faster at about eight cores. Frames per second at 2, 4, 8 and more cores:

| | 2 | 4 | 8 | more |
|---|---|---|---|---|
| Ryzen 9 9950X3D | 16.8 | 23.0 | 24.2 | 23.1 (16) |
| Ryzen 7 5800X | 9.6 | 12.6 | 13.5 | |
| Apple M1 Pro | 11.3 | 15.3 | 16.6 | 16.7 (10) |
| Apple M2 (Air) | 11.2 | 11.9 | 12.1 | |

The toolkit gives each decode four, which suits it. The Air, which has no fan, gains almost nothing beyond two.
The same capture exported through `tbc-video-export` from both decoders gave the same frame count and the same dropout count, with luma PSNR averaging 45 dB between them. Check a few of your own tapes before relying on it for a master: it is a young decoder.

Earlier, on one 26 second capture, `tape-decode` ran at 35, 25, 28.5 and 30 frames/s on the same four machines.
Short samples flatter the decoder, so use the figures above. Raw results for every run are in
`benchmark/published/kirby-2026-11` in the repository; see [[Benchmarking]].

## Recording at 20 MS/s

A recorder set to 20 million samples a second gives the decoder half as many samples, and it decodes much
faster. The toolkit reads the rate a capture was recorded at from the file itself (the `DDD_SAMPLE_RATE_HZ`
tag, which `ddd-gui` writes) and tells the decoder, so a 20 MS/s capture decodes correctly with no setting to
change. A capture that does not say its rate stops with a message rather than being guessed at.

`tape-decode` on minutes 30 to 40 of the Kirby capture, resampled to 20 MS/s (the same recording, so only the rate differs):

| | 40 MS/s | 20 MS/s | Faster by |
|---|---|---|---|
| Ryzen 9 9950X3D | 22.9 fps | 39.6 fps | 1.7 times |
| Ryzen 7 5800X | 12.8 fps | 20.0 fps | 1.6 times |
| Apple M1 Pro | 15.4 fps | 28.1 fps | 1.8 times |

It is not twice as fast because some of the work does not depend on the rate. On a 26 second capture the luma of the
20 MS/s decode matched the 40 MS/s one at 45.8 dB PSNR. For comparison, the maker of the Rust GUI reports about
38 to 46 fps on a base M1 MacBook Pro and about 140 fps on an M4 Pro, recording video at 20 MS/s (or 16 MS/s).
Their figures were on short samples, so they are not directly comparable with ours.

## Differences

| | `tape-decode` | `vhs-decode` |
|---|---|---|
| Input | FLAC captures (`.flac`, `.ddd.flac`) | FLAC, `.ldf` and `.lds` |
| Segment mode | Not available | Available ([[Segment Mode]]) |
| No resample | Always on | A setting |
| Progress | Updates every 250 frames | Every frame |

A decode setting the chosen decoder does not have is greyed out on the flags screen; one it always applies
is shown on and locked. See [[Project Flags]]. Free-form decode parameters can be written in either
decoder's spelling and are rewritten for the chosen one. Anything the toolkit does not recognise is passed
to the decoder unchanged, so the decoder itself accepts or refuses it.

## Converting old captures to FLAC

`tape-decode` reads FLAC only, so an old `.lds` or `.ldf` capture must be converted first:

```bash
python3 convert_to_flac.py Capture.lds
```

| Option | Effect |
|---|---|
| several files | `python3 convert_to_flac.py A.lds B.ldf` converts each in turn |
| `-o DIR` | Write the results to `DIR` instead of beside each original |
| `--level N` | FLAC compression level 0 to 12 (default 8) |
| `--overwrite` | Replace an existing `.ddd.flac` (it is never replaced otherwise) |
| `--no-verify` | Skip the check below. Faster, not recommended |

The result is the same kind of file the capture application writes: `Capture.ddd.flac` (mono 16-bit, with
the real 40 MHz rate in a tag) and a `Capture.ddd.yaml`. Every conversion is checked. A hash of the samples
as read is compared with a hash of the samples decoded back out of the new file, and the file is only kept
if they match. The original is never changed or deleted. On an M1 Pro Mac, 10 seconds of capture took about
20 seconds to convert and check, so an hour of tape is a long job. Run it on a fast machine, or on a few
files at once in separate terminals.

Because the project name stays the same, `Capture.lds` and `Capture.ddd.flac` are the same project in the
toolkit. Delete the old file yourself once you are satisfied with the new one.

## Adding another decoder

Decoders are small classes in `decoder_backends.py` (the command line, progress, output files and refusals),
and the settings each one understands are listed in `project_flags.py`. A new decoder is one class plus its
column in that list.
