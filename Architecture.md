# Architecture

How the toolkit fits together: what captures, what decodes, what the toolkit adds, and where you can swap parts.

## The big picture

The toolkit does not capture or decode RF itself. It drives other programs, runs the steps in order and keeps the
books. The capture application writes the RF file, a decoder turns it into a picture, and the toolkit's own work is
the audio, the calibration, the job queue and the archive checks.

```mermaid
flowchart LR
    VCR["VCR or tape deck"] --> ADC["Capture hardware<br/>Domesday Duplicator"]
    VCR --> AUD["Audio capture<br/>Clockgen Lite, sox and flac"]

    subgraph CAP["1. Capture (pluggable)"]
        ADC --> CB["Capture backend<br/>ddd-gui or ddd-legacy"]
    end

    CB --> RF["RF capture<br/>Name.ddd.flac and Name.ddd.yaml"]
    AUD --> AF["Audio capture<br/>Name.flac"]

    subgraph DEC["2. Decode (pluggable)"]
        RF --> DB["Decoder backend<br/>tape-decode or vhs-decode"]
    end

    DB --> TBC["Name.tbc, Name_chroma.tbc<br/>and Name.tbc.json"]
    TBC --> EXP["3. Export<br/>tbc-video-export and ffmpeg"]
    EXP --> VID["Name_ffv1.mkv"]
    AF --> ALN["4. Align audio<br/>calibrated delay"]
    ALN --> AA["Name_aligned.wav"]
    VID --> MUX["5. Final mux<br/>ffmpeg with libsoxr"]
    AA --> MUX
    MUX --> FIN["Name_final.mkv"]
```

What the toolkit does itself:

- **Audio.** It records the clockgen audio alongside the RF capture and lines the two up with a delay it measures
  during calibration. See [[Audio Synchronisation]] and [[VHS Timecode Calibration]].
- **Job queue and scheduler.** Every step is a queued job. Decodes are pinned to their own CPU cores so they do not
  fight each other. See [[Prioritisation and Queuing]].
- **Checks.** Hashes for every output and the validation of compressed masters. See [[Checksums and Verification]].

## Two things that are pluggable

Capture and decode each sit behind a small interface, with a setting in `config/config.json` to choose which one the
toolkit uses. Exactly one of each is used. If it is missing, or cannot do what you asked, the job stops and says
why. Nothing is tried in its place.

```mermaid
flowchart TB
    CFG["config/config.json"]

    CFG -->|capture_backend| CI["Capture backend interface<br/>capture_backends.py"]
    CFG -->|decoder_backend| DI["Decoder backend interface<br/>decoder_backends.py"]

    subgraph CAPS["Capture backends"]
        CI --> G["ddd-gui<br/>upstream Domesday Duplicator app<br/>current firmware<br/>writes .ddd.flac"]
        CI --> L["ddd-legacy<br/>forked app, original firmware<br/>writes .lds"]
        CI -.-> M["MISRC<br/>planned, not written yet"]
    end

    subgraph DECS["Decoder backends"]
        DI --> T["tape-decode<br/>Rust decoder, the default<br/>reads FLAC"]
        DI --> V["vhs-decode<br/>upstream Python decoder<br/>reads FLAC, .ldf and .lds"]
    end
```

Adding a backend means writing one small class (the command to run, how to read its progress, what files it writes)
and registering it. Nothing else in the toolkit names a specific program. A test fails if it does.

| | Capture backend | Decoder backend |
|---|---|---|
| Interface | `capture_backends.py` | `decoder_backends.py` |
| Chosen with | `capture_backend` (default `auto`, picks from the attached board) | `decoder_backend` (default `tape-decode`) |
| Today | `ddd-gui`, `ddd-legacy` | `tape-decode`, `vhs-decode` |
| Settings | Fixed by the capture program | Each decoder's own, listed once in `project_flags.py` and shown greyed out or locked where a decoder lacks them (see [[Project Flags]]) |

The capture program, `ddd-gui`, comes from the **upstream Domesday Duplicator project**. The toolkit uses it for the
capture and nothing else. The picture comes from the decoder you chose, which reads the file the capture program
wrote. The `DDD_SAMPLE_RATE_HZ` tag that `ddd-gui` writes into each `.ddd.flac` is what tells the decoder the rate to use, so
a 20 MS/s recording decodes at 20.

## Compiled or binary: how the decoders get installed

Every program the toolkit uses comes either **compiled** on your machine or as a **prebuilt binary**. That is the only
difference between the two modes of `./setup.sh`. Both put the finished program in the same place, so the rest of the
toolkit cannot tell which it has.

```mermaid
flowchart TB
    S["./setup.sh"] --> MODE{"Mode"}

    MODE -->|"easy (default)"| E["Prebuilt binaries<br/>about five minutes"]
    MODE -->|"--performance"| P["Compiled for this CPU<br/>30 to 60 minutes"]

    E --> E1["install-tape-decode.sh --mode easy<br/>newest release binary for the CPU"]
    E --> E2["install-vhs-decode-binary.sh<br/>upstream AppImage"]
    E --> E3["install-tbc-tools.sh<br/>prebuilt ld-analyse and friends"]

    P --> P1["install-tape-decode.sh --mode performance<br/>cargo build, target-cpu native"]
    P --> P2["build-vhs-decode.sh<br/>pip build with Rust extension"]
    P --> P3["build-ldf-reader.sh, build-ffmpeg.sh<br/>and the ld tools"]

    E1 --> ENV["Command in the<br/>ddd-capture-toolkit conda environment"]
    E2 --> ENV
    E3 --> ENV
    P1 --> ENV
    P2 --> ENV
    P3 --> ENV

    ENV --> TK["The toolkit runs<br/>tape-decode, vhs-decode and the rest by name"]
```

| Build | Meaning | Made by |
|---|---|---|
| **native** (compiled) | Built on your machine for every instruction your CPU has. Fastest. | `./setup.sh --performance` |
| **generic** (compiled) | The same code built for a plain baseline CPU. Slowest, used as the control in benchmarks. | Not installed by setup; the [[Benchmarking]] tool builds it |
| **release** (binary) | A program the project published, nothing compiled. May be older than the current source. | `./setup.sh` (easy mode) |

The same scripts are what the benchmark uses, so a result measures what setup would install. See [[Benchmarking]] and
the speed table in [[Decoders]].

## Around the edges

```mermaid
flowchart LR
    OLD["Old captures<br/>.lds or .ldf"] -->|"convert_to_flac.py"| NEW["Name.ddd.flac<br/>checked sample for sample"]
    NEW --> TK["Toolkit"]

    BENCH["benchmark/bench.py"] -->|"calls the same build scripts"| BS["build-scripts/"]
    SETUP["setup.sh"] --> BS
    BS --> BINS["tape-decode, vhs-decode builds"]
    BENCH -->|"times"| BINS
```

- **Old captures** are converted with `convert_to_flac.py`; see [[Decoders]].
- **Benchmarking** calls the same build scripts as setup, into a scratch folder, so it never touches your install and
  cannot drift away from it; see [[Benchmarking]].

## Where the code lives

| Piece | File |
|---|---|
| Capture backends | `capture_backends.py` |
| Decoder backends | `decoder_backends.py` |
| Decode settings for each decoder | `project_flags.py` |
| Job queue | `job_queue_manager.py` |
| CPU pinning | `cpu_affinity.py` |
| Capture file formats and sample rate | `rf_formats.py` |
| Install and build scripts | `setup.sh`, `build-scripts/` |
| Old-capture converter | `convert_to_flac.py` |
| Benchmark | `benchmark/bench.py` |
