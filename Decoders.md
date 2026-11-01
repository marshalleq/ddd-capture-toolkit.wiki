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
  CPU supports. That release is older than the current source, so it is noticeably slower (about 19 fps
  against about 35 on the same capture).
- **Performance mode** fetches the current source and compiles it for your CPU. This is the fast one.

## Speed

All the builds we measured, on every machine we tried:

| Build (frames per second, higher is faster) | Ryzen 9 9950X3D | Ryzen 7 5800X | Apple M1 Pro | Apple M2 (Air) |
|---|---|---|---|---|
| **tape-decode**, compiled for the CPU (current source) | **35** | **25** | **28.5** | **30** |
| tape-decode, easy-mode release (best x86-64 build for the CPU) | 19 | 13 | not built | not built |
| tape-decode, generic x86-64 build | 7.6 | 5.9 | n/a | n/a |
| vhs-decode v0.4.0, compiled | 8.6 | 4.6 | 5.2* | not tried |
| vhs-decode v0.4.0, easy-mode AppImage | 8.0 | 4.5 | n/a | n/a |
| vhs-decode March 2026, compiled | 12.3 | 6.7* | 7.1* | not tried |

Each figure is a typical result of two to six decodes of the same 26 second PAL capture (668 frames, FLAC), using four cores or
threads. On the two Ryzens the decode is pinned to four cores; the Macs cannot pin, so they get four
threads with the rest of the chip free. An hour of PAL is 90,000 frames, so divide by the figure: 35 frames/s
is 43 minutes, 8.6 is 2.9 hours, 4.6 is 5.4 hours. With eight threads `tape-decode` reaches about 43 on the
9950X3D, 42 on the M1 Pro and 36 on the M2. Figures marked * were measured on a 10 second sample
instead (the M1 Pro `vhs-decode` rows, and the March 2026 row on the 5800X), where start-up time lowers every
result a little; the rest are the 26 second capture. On the M1 Pro the March 2026 build read an uncompressed
`.lds` and v0.4.0 read FLAC. The Air has no Python, so it was only run with `tape-decode`. The M2 binary was built on the M1 Mac
for the M2 chip (`target-cpu=apple-m2`).

`tape-decode` stops getting faster at about eight cores. The toolkit gives each decode four, which suits it. The same capture exported through `tbc-video-export` from both decoders gave the same frame count and the same dropout count, with luma PSNR averaging 45 dB between them. Check a few of your own tapes before relying on it for a master: it is a young decoder.

## Recording at 20 MS/s

A recorder set to 20 million samples a second gives the decoder half as many samples, and it decodes much
faster. The toolkit reads the rate a capture was recorded at from the file itself (the `DDD_SAMPLE_RATE_HZ`
tag, which `ddd-gui` writes) and tells the decoder, so a 20 MS/s capture decodes correctly with no setting to
change. A capture that does not say its rate stops with a message rather than being guessed at.

`tape-decode` on one 26 second PAL capture, resampled to 20 MS/s (the same recording, so only the rate differs):

| Apple M1 Pro | 40 MS/s | 20 MS/s |
|---|---|---|
| 4 threads | 28.5 fps | 44 fps |
| 8 threads | 42 fps | 67 fps |

That is about 1.6 times faster, not twice, because some of the work does not depend on the rate. The luma of the
20 MS/s decode matches the 40 MS/s one at 45.8 dB PSNR. For comparison, the maker of the Rust GUI reports about
38 to 46 fps on a base M1 MacBook Pro and about 140 fps on an M4 Pro, recording video at 20 MS/s (or 16 MS/s).
That agrees with our M1 Pro figure.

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
