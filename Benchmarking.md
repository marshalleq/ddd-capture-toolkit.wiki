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

**ffmpeg builds.** Export (`tbc-video-export`, FFV1) and the final mux of the same ten minutes, with the stock conda
ffmpeg ("release"), one compiled for the CPU (native) and one compiled generic. The first attempt failed on both Linux
machines (a dropped download and a missing exporter) and was re-run. Frames per second, two runs each:

| | Ryzen 9 9950X3D | Ryzen 7 5800X |
|---|---|---|
| Export, release | 200.6 | 94.0 (89.7 to 98.3) |
| Export, native | 200.6 | 102.2 (100.3 to 104.1) |
| Export, generic | 200.5 | 94.4 (85.9 to 102.8) |
| Mux, release | cannot (no libsoxr) | cannot (no libsoxr) |
| Mux, native | 2,459 | 274 (197 to 352) |
| Mux, generic | 2,703 | 394 (221 to 568) |

The ffmpeg build makes no practical difference. On the 9950X3D the three exports are identical to within 0.1%. On the 5800X
the native build is about 8% ahead of the others, but the ranges overlap, so we would not claim it. An hour of tape exports in
7 minutes on the 9950X3D and about 16 on the 5800X, against a decode of 66 and 118 minutes, so the exporter is not where the time
goes. The mux takes a minute to a few minutes per hour and varies a lot from run to run. What does matter is libsoxr: the conda
ffmpeg does not have it and cannot do the toolkit's mux at all. The export holds a lot of memory (21 GB on the 9950X3D, 11 GB on the
5800X) because `tbc-video-export` runs with `--threads 0`.

**What did not work, and what it means:**

- **The March 2026 `vhs-decode` on FLAC** failed on the 9950X3D and the M1 Pro ("Completed without handling any
  frames") and worked on the 5800X (7.0 frames/s). The cause is the machines, not the decoder. That older build
  reads FLAC by running a separate `ld-ldf-reader` program found on the path, and each machine had a different one.
  The 5800X has the compiled C reader the old build expects. The 9950X3D has the newer Python reader, which takes
  different arguments. The M1 Pro has a stray `/usr/local/bin/ld-ldf-reader` that will not even start, because it
  wants a Homebrew ffmpeg library (`libavformat.61`) that is not installed. Reading `.lds` avoids the reader, which is
  why the `.lds` figures are the ones in the table.
- **The Air** is fanless and slows down within minutes of a sustained decode; see the next section.
- **The lid.** The Domesday Duplicator is a board in a case, and for the first twenty minutes of the Kirby
  recording the case's top cover (its "lid", nothing to do with a laptop) was off. Minutes 5 to 15 (lid off) decode
  faster than minutes 30 to 40 (lid on), but they are different parts of the tape and we did not compare picture
  quality. The experiment still has to be done properly.
- **The slices.** A slice is a ten minute piece cut out of the whole capture so that the many tests do not each
  need an hour. Every machine holds an identical copy of the whole capture (the checksums match). `obiwan` and the
  5800X cut their own slices from it and the M1 Pro cut its own, so the slice files differ in a few bytes (the
  encoder writes its own version into the header) but the FLAC audio checksums inside them are identical, so
  they hold exactly the same recording. The Air was given copies of `obiwan`'s.

## The Air under a long decode

A fanless MacBook Air gets hot, so a long decode there does not run at the speed of a short one. `benchmark/thermal.py`
measures it: the machine sits idle first, a 45 second probe decode is timed while it is cool, then the same ten minutes
of tape is decoded over and over while the CPU clock, CPU power and macOS's thermal pressure are logged every ten seconds.
It stops twenty minutes after it sees the machine slow down, then repeats the probe now and then until the speed is back.
(Apple silicon gives a program no die temperature, so the clock, power and thermal pressure are the evidence.)

The M2 Air (16 GB, plugged in, lid open), after 20 minutes idle, with `tape-decode` on four threads:

| Minutes into the decode | Decode speed | CPU clock | CPU power | Thermal pressure |
|---|---|---|---|---|
| 0 to 2 | 29.7 fps | 3184 MHz | 18.1 W | Nominal |
| 2 to 4 | 20.5 fps | 2988 MHz | 15.1 W | Moderate, then Heavy |
| 6 to 8 | 10.8 fps | 2579 MHz | 9.4 W | Heavy |
| 12 to 14 | 10.7 fps | 2497 MHz | 8.6 W | Heavy |
| 24 to 26 | 10.2 fps | 2388 MHz | 7.7 W | Heavy |

- **It slows after about 4 minutes** and has settled at about a third of its cool speed by minute 6. The clock falls by a
  quarter and the power by more than half. macOS reported Moderate pressure at 2.2 minutes and Heavy soon after.
- **Straight afterwards** a probe ran at 23.1 fps against 29.8 when cool, and it was back to 30.7 after **6 minutes idle**. So
  it recovers quickly, which suggests the cool baseline needs only a few minutes idle rather than the 20 we used.
- **The speed is not only heat.** It came back to 23 fps between minutes 18 and 22 while the clock stayed low, because the
  loop had started the ten minutes of tape again and the first stretch of it decodes faster (the picture matters; see
  above). Read the clock and power columns as the thermal evidence and the speed as a mix of the two.
- **What this means for the whole-capture figure.** The Air's 15.6 fps over 52 minutes is the throttled speed averaged with
  the faster, easier stretches of the tape. An hour of tape on a fanless Air takes well over the 96 minutes quoted if it
  is a hard tape, and the machine will be running at about a third of its cool speed for most of it.
- **The cool baseline here** was 20 minutes idle with the machine on AC power (load average 2.4 falling to 1.0, thermal
  pressure Nominal). We did not measure how long it takes to cool without a fan beyond the probe recovering in 6 minutes.

Results: `benchmark/published/thermal-2026-11/air/`.

