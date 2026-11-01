# Quick Start

From a fresh checkout to a decoded tape. For the details behind each step, follow the links.

## 1. Install (or update)

```bash
git clone --recurse-submodules https://github.com/marshalleq/ddd-capture-toolkit.git
cd ddd-capture-toolkit
./setup.sh
```

For an existing install, update with:

```bash
git pull
./setup.sh
```

`setup.sh` is the only thing you run. It installs and updates everything, including the decoders, and
prints anything you have to install yourself (such as `sox`). Two modes:

| Mode | Command | What you get |
|---|---|---|
| Easy (default) | `./setup.sh` | Prebuilt programs, about five minutes. Needs `ffmpeg` with libsoxr from your system. |
| Performance | `./setup.sh --performance` | Everything compiled for your CPU. 30 to 60 minutes, and the decoder runs noticeably faster. Needs `cargo`. |

More detail: [[Getting Started]].

## 2. Start the toolkit

```bash
conda activate ddd-capture-toolkit
./start.sh
```

## 3. Capture

Menu option 1. The toolkit starts the RF capture program and the audio capture together. Captures are
FLAC (`Name.ddd.flac` plus `Name.ddd.yaml`). Calibrate the audio delay once, using the calibration routines in the main menu: see [[Audio Synchronisation]] and [[VHS Timecode Calibration]].

## 4. Decode, export and finish

Menu option 2 opens the Workflow Control Centre, which lists your captures as projects.

| Type | Does |
|---|---|
| `1D` | Decode project 1 |
| `1E` | Export project 1 to video |
| `1A` | Align the audio |
| `1F` | Final mux (video plus audio) |

Or queue everything and walk away: the scheduler runs the steps in order. See [[Workflow Control Centre]].

## Choosing the decoder

The toolkit has two decoders and uses **tape-decode** (the fast Rust decoder) by default:

| Decoder | Use it for |
|---|---|
| `tape-decode` (default) | Almost everything. About two and a half times faster. FLAC captures only. |
| `vhs-decode` | Segment mode, or captures that are not FLAC. |

To switch, change the line in `config/config.json` and save:

```json
"decoder_backend": "vhs-decode"
```

Run `python3 check_dependencies.py` to confirm the chosen decoder is installed. Details, speed
figures and the differences between the two: [[Decoders]].

## If something fails

A failed job says why on its row in the matrix. The common ones:

- **"tape-decode not found"**: run `./setup.sh`.
- **"will not decode over an earlier decode's files"**: delete the old `.tbc` files for that project, then decode again.
- **"tape-decode reads FLAC captures"**: the capture is an old `.lds` or `.ldf`. Convert it (see below), or set `decoder_backend` to `vhs-decode`.

## Converting old captures to FLAC

```bash
python3 convert_to_flac.py Capture.lds
```

This writes `Capture.ddd.flac` and `Capture.ddd.yaml` beside the original, after checking that the new file decodes to exactly the same samples. It takes `.lds` and `.ldf`, several files at once, and `-o DIR` to write elsewhere. The original is never changed or deleted. More: [[Decoders]].

More: [[Troubleshooting]].
