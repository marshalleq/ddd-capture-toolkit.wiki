# Benchmarking

The benchmark measures how fast each decoder build decodes the same capture on your machine, and writes a table
you can compare with other machines. It works on Linux and macOS. Windows is untested. It lives in the toolkit's
`benchmark/` folder, is not part of `./setup.sh`, and changes nothing in your installation.

```bash
conda activate ddd-capture-toolkit
python3 benchmark/bench.py --sample Capture.ddd.flac --seconds 20 --variants tape-decode@native,tape-decode@generic
```

Builds are made by the toolkit's own scripts in `build-scripts/` (the ones setup uses), into `benchmark/work/`.
What it measures is therefore what setup would install, and it cannot drift away from setup.

## What the builds are

Every build is named after how it was made. The same source code can run at very different speeds depending on
how it was compiled, so the benchmark keeps them apart.

| Name | What it is | Who gets it |
|---|---|---|
| **native** | Compiled from source on your machine, told to use every instruction your CPU has (`-C target-cpu=native`). It runs only on that CPU model or newer. | `./setup.sh --performance` |
| **generic** | The same source compiled for a plain baseline CPU, using no CPU-specific instructions (x86-64 version 1, or the basic ARM64 set). It runs on any machine of that kind, and is the slowest. | Nobody by choice. It is the control: native against generic is the pure effect of compiling for your CPU |
| **release** | A prebuilt program the project published. For `tape-decode` it is the newest release binary, in the best x86-64 level your CPU supports (v1 to v4). For `vhs-decode` it is the AppImage. Nothing is compiled, and it may be older than the current source. | `./setup.sh` (easy mode) |

What happens to be installed in your toolkit environment is written into the results so a result says what
the machine runs, but it is never measured as such: you name the build you want.

So **release** against **native** is what changing from easy mode to performance mode does to you, and **native**
against **generic** is how much of that is the compiler alone.

## Choosing what to measure

`--variants` takes a comma separated list. Put `#a label` after one to name it in the table.

| Variant | Meaning |
|---|---|
| `tape-decode@release` | namazso's newest release binary for this CPU (Linux x86-64) |
| `tape-decode@native` | Built from source for this CPU. `@native:REF` builds a tag, branch or commit |
| `tape-decode@generic` | The same source built without CPU-specific instructions |
| `vhs-decode@release` | Upstream's AppImage (Linux) |
| `vhs-decode@REF` | Built from `external/vhs-decode` at `REF`, such as `vhs-decode@v0.4.0` or `vhs-decode@efc3818f`. Add `:generic` for a portable build |
| `ffmpeg@release` | The conda-forge ffmpeg package, in a scratch environment (what easy mode installs) |
| `ffmpeg@native` | ffmpeg built for this CPU by `build-scripts/build-ffmpeg.sh` (what performance mode installs) |
| `ffmpeg@generic` | The same ffmpeg built without CPU-specific instructions |
| `exe=PATH:KIND` | A program you already have. `KIND` is `tape-decode`, `vhs-decode` or `ffmpeg` |

With no `--variants`, the tool measures the `tape-decode` native and generic builds, plus the release binary on x86-64 Linux. A build that fails is reported with the reason and left out of the table. Nothing takes its place.

## What it measures

| Step | How | Which builds |
|---|---|---|
| **Decode** | The sample is decoded by each decoder build, with the toolkit's own command line | `tape-decode@...`, `vhs-decode@...` |
| **Decode by cores** | The same decode on 2, 4, 8, 16 ... cores: `--cores 2,4,8,16`. It adds a table of frames per second by core count, which shows where more cores stop helping | the decoder builds |
| **Export** | `tbc-video-export` with the toolkit's options (all threads, FFV1) turns the decoded sample into video, with each ffmpeg build | `ffmpeg@...` |
| **Final mux** | The toolkit's mux command: copy the video, resample the audio to 96 kHz with libsoxr, encode it as FLAC | `ffmpeg@...` |

To time export and mux, name at least one decoder variant as well as the ffmpeg builds. The sample is decoded once
with the first decoder in the list and the result is reused for every ffmpeg build, so the ffmpeg builds are
compared on identical input. Export and mux run unpinned on all cores. A ffmpeg without libsoxr cannot do the mux,
and the table says so.

**Audio alignment is not included.** The align step does not use ffmpeg: it runs `sox` and the alignment program
(under `mono`), so a compiled ffmpeg cannot change it. It could be timed as a step of its own later.

## The sample

Drop a capture into `benchmark/samples/` and name it: `--sample kirby-pal`. `--list-samples` shows what is there. A
`<name>.sample.json` beside the capture says what it is (description, `standard`, `player`, `tape`, notes), and all of
it is copied into the results together with the sample's length, size and a fingerprint, so two people can tell
whether they measured the same file. This is how a second copy of a tape from a different player becomes a second
sample: drop it in under its own name and run the same command.

A capture at 40 MS/s is about 120 GB an hour. A machine that cannot hold the whole thing can use part of it:
`--seconds 600 --start 300` cuts ten minutes from the middle (about 20 GB of free space in the work folder).

- `--sample FILE` is a `.ddd.flac` capture. `--seconds N --start S` cuts N seconds from it.
- `--repeat-to SECONDS` repeats the sample until it is about that long, so a short boring capture becomes a long
  run (`--repeat-to 600` for ten minutes). The joins cost a moment of lost sync each, nothing more.
- `--lds` also runs the `vhs-decode` builds on an uncompressed `.lds` copy. Use it for builds older than v0.4.0,
  which read FLAC through a separate `ld-ldf-reader` program that may not be installed.
- `--standard ntsc` for NTSC captures. An hour of tape is then 29.97 frames per second rather than 25.

Pick a sample that stays much the same: a static scene, a lecture, a washing machine, and use a long one. Decode
speed depends on the tape: two stretches of one capture differed by 1.6 to 1.9 times on every machine we tried, and a
26 second sample ran faster than the same machine managed over the whole capture. Compare builds only on the same
sample, and say what the sample was whenever you publish a result.

### Recorded at 20 MS/s

The Domesday Duplicator records 40 million samples a second, and a recorder set to 20 million gives the decoder
half as many samples to chew through. That alone makes it much faster, so results at different sample rates
must never be mixed in one table. Two ways to test it:

- `--resample-to 20` makes a 20 MS/s copy of your 40 MS/s sample and decodes that. The picture content is
  identical, so the difference is purely the rate. This is the clean speed comparison.
- A real recording at 20 MS/s of the same tape section. The content is not identical to the 40 MS/s one (two
  recordings of a tape never are), but it checks that the resampled copy behaves like what the hardware writes. It
  is also the only way to compare picture quality between the two rates.

The clean comparison needs only the first. Record one real 20 MS/s capture for the second check.

## Method

One discarded warm-up, then `--runs` timed runs (default 3) of every build in turn, so slow drift affects them all
alike. On Linux each decode is pinned to `--cores` physical cores (default 4), chosen the way the toolkit chooses
them. macOS cannot pin, so a decode there runs on four threads with the rest of the chip free.

If another decode starts on the machine while a run is going, that run is marked disturbed and left out of the
figures, and the tool waits up to two minutes for one already running to finish before it starts. Leave the
machine alone while it runs. A process counts as a decode only when the program itself is a decoder; a command that
just mentions the name, such as `ps | grep tape-decode`, does not. (Earlier versions of the tool counted those, and
the first run of the long Kirby benchmark was dropped on three machines for that reason.)

## Results

Written to `benchmark/results/<host>-<date>/`: `results.csv` (every run), `results.json` (with the machine's
details) and `summary.md` (the table). Peak RAM is sampled once a second, so it is a floor. When you share a
result, include the `summary.md`, the exact command, and what the sample was.

The table in [[Decoders]] was produced with this method.

## The Kirby run

The figures in [[Decoders]] come from one long run on four machines (Ryzen 9 9950X3D, Ryzen 7 5800X, Apple M1 Pro and
an M2 Air). The sample was a 52 minute PAL capture of a Kirby instructional video, recorded with a Philips DVP3050V.
Each machine ran the same stages in turn: the whole capture; minutes 30 to 40 at 2, 4, 8 and more cores; native,
generic and release builds; minutes 5 to 15; the same minutes 30 to 40 resampled to 20 MS/s; ffmpeg builds; and
the older `vhs-decode` versions. The Air ran only the first four of those (it has no Python 3.10, ffmpeg or
`vhs-decode`, and it was not given the 20 MS/s stage). The raw `results.json`, `results.csv` and `summary.md` of every stage are in
`benchmark/published/kirby-2026-11/`.

**What did not work, and what it means:**

- **ffmpeg builds are not compared.** The stage failed on the 9950X3D (the scratch environment had no
  `tbc-video-export`), and the native ffmpeg build could not download its source from ffmpeg.org on either Linux
  machine. On the 5800X the stock conda ffmpeg and a generic build ran export at about the same speed (98.7 and
  96.6 frames/s, ranges overlapping), and the generic build's final mux ran at 745 frames/s (about two minutes for an
  hour). The conda ffmpeg cannot do the mux because it has no libsoxr. Whether a native ffmpeg is any faster is
  unmeasured.
- **The March 2026 `vhs-decode` on FLAC** failed on the 9950X3D and the M1 Pro ("Completed without handling any
  frames") and worked on the 5800X (7.0 frames/s). We have not found out why. Its `.lds` figures are in the table.
- **The Air** gained little from more than two cores and its full-capture run, at 15.6 frames/s, is about half the
  speed of its 26 second test (30). We have not checked whether it was throttling.
- **The lid.** The Domesday Duplicator is a board in a case, and for the first twenty minutes of the Kirby
  recording the case's top cover (its "lid", nothing to do with a laptop) was off. Minutes 5 to 15 (lid off) decode
  faster than minutes 30 to 40 (lid on), but they are different parts of the tape and we did not compare picture
  quality. The experiment still has to be done properly.
- **The slices.** A slice is a ten minute piece cut out of the whole capture so that the many tests do not each
  need an hour. Every machine holds an identical copy of the whole capture (the checksums match). `obiwan` and the
  5800X cut their own slices from it and the M1 Pro cut its own, so the slice files differ in a few bytes (the
  encoder writes its own version into the header) but the FLAC audio checksums inside them are identical, so
  they hold exactly the same recording. The Air was given copies of `obiwan`'s.
