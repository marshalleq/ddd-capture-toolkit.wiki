# Getting Started

New here? [[Quick Start]] covers install to first decode on one page. [[Decoders]] explains the two decoders and which one the toolkit uses by default.

This guide walks you through installing and setting up the DDD Capture Toolkit.

## Prerequisites

Before you begin, ensure you have:

- **Conda** - Miniconda or Anaconda package manager
- **Git** - For cloning and managing submodules
- **Rust (cargo)** - Only for Performance mode, to compile vhs-decode
- **Domesday Duplicator hardware** - For RF capture
- **Clockgen Lite mod** - Recommended for synchronised audio capture
- **Linux** - Primary supported platform (macOS and Windows via WSL also work)

### System packages (Linux)

A few programs cannot come from conda, so you install them with your package manager. Setup checks for them at the start and again at the end, and prints the ones that are missing together with the command to run. It never installs anything with `sudo` itself.

| Package | Used for |
| --- | --- |
| `sox` | Audio capture. It must be the system build: conda's `sox` has no ALSA driver |
| `pv` | Progress bars while compressing |
| `dvdauthor` | Creating calibration DVDs |
| `genisoimage` (`cdrtools` on Arch and openSUSE) | Creating calibration DVD images |

```bash
# Fedora / RHEL
sudo dnf install sox pv dvdauthor genisoimage

# Debian / Ubuntu
sudo apt install sox pv dvdauthor genisoimage

# Arch
sudo pacman -S sox pv dvdauthor cdrtools

# macOS (the DVD tools only)
brew install cdrtools dvdauthor
```

## Installation

### Step 1: Clone the Repository

Clone the repository with all submodules:

```bash
git clone --recurse-submodules https://github.com/yourname/ddd-capture-toolkit.git
cd ddd-capture-toolkit
```

If you've already cloned without submodules:

```bash
git submodule update --init --recursive
```

### Step 2: Run Setup

`setup.sh` creates the `ddd-capture-toolkit` conda environment and installs the tools into it. It has two installation modes. Run `./setup.sh --help` at any time for the full list of options.

#### Easy Mode (the default)

```bash
./setup.sh
```

- Uses pre-compiled conda packages
- Linux: downloads upstream's prebuilt vhs-decode release (the same code Performance mode compiles, currently v0.4.0) and the tbc-video-export AppImage, which bundles the export tools. The vhs-decode on PyPI is not used: it is a release behind (0.3.8.1) and crashes under the NumPy 2 that conda installs
- macOS and Windows: vhs-decode comes from PyPI (0.3.8.1) with a warning. Use `--performance` there for the current release
- Approximately 5 minute setup
- Good performance for most users; recommended for trying the toolkit

#### Performance Mode

```bash
./setup.sh --performance
```

- Removes any existing `ddd-capture-toolkit` environment and creates a fresh one
- Compiles from source with CPU-specific optimisations, in this order: the ld-tools (from `external/ld-decode`), vhs-decode (including its Rust extension), FFmpeg, and the ld-ldf-reader
- 30-60 minute setup time
- Typically 10-30% faster processing
- Recommended for production archival work
- Needs **git** and a **Rust toolchain (cargo)**. Setup checks for them before it starts. To install Rust: `sudo dnf install rust cargo` (Fedora), `sudo apt install cargo rustc` (Debian/Ubuntu), `sudo pacman -S rust` (Arch), `brew install rust` (macOS), or see [rustup.rs](https://rustup.rs)

To keep a log while you watch the build:

```bash
./setup.sh --performance 2>&1 | tee setup.log
```

#### Setup options

| Option | What it does |
| --- | --- |
| `--easy` | Easy mode. This is the default, so the option is optional |
| `--performance` | Performance mode: compile the tools from source |
| `--uninstall` | Remove the conda environment. Your projects, captures and configuration are kept |
| `--vhs-decode-version VERSION` | Which vhs-decode release to use. The default is the newest release. Give a tag such as `v0.4.0` for a specific one. In Performance mode `latest` builds the newest commit |
| `--jobs N` | Number of parallel build jobs (performance mode). The default is chosen automatically |
| `--safe` | Safe optimisations only, without `-march=native` (performance mode). Use it if the build will run on a different CPU |
| `--force` | Skip confirmation prompts, for scripting |
| `--no-update-check` | Do not check whether a newer toolkit version is available |
| `--platform X` | Override platform detection (`linux`, `macos` or `windows`) |
| `--help` | Show the built-in help |

Examples:

```bash
# Build a specific vhs-decode release
./setup.sh --performance --vhs-decode-version v0.4.0

# Build the newest vhs-decode commit
./setup.sh --performance --vhs-decode-version latest

# Performance mode using 4 build jobs
./setup.sh --performance --jobs 4

# Remove the toolkit (asks first), or without asking
./setup.sh --uninstall
./setup.sh --uninstall --force

# Clean reinstall
./setup.sh --uninstall --force && ./setup.sh
```

#### What setup checks and reports

- **Before it starts:** if your copy of the toolkit is behind its git remote, setup stops and asks you to run `git pull` and then run setup again. (Being offline only gives a warning. `--no-update-check` skips the check.)
- **System packages:** at the start and the end it lists any of the system packages above that are missing, with the install command for your package manager.
- **At the end:** setup lists any decode or export tools found *outside* the toolkit environment, such as an old copy in `/usr/bin`, which can hide the environment's own copy. For each one it says how it got there (system package, Homebrew, pip or a manual install) and the command that removes it. Setup never removes anything itself.
- **Finally:** it runs the dependency check (the same as **System > Check Dependencies** in the main menu) and shows the result.

### Step 3: Activate and Launch

```bash
conda activate ddd-capture-toolkit
python3 ddd_main_menu.py
```

Or use the convenience script:

```bash
./start.sh
```

## First-Time Configuration

### Configure Processing Locations

Before you can process files, tell the toolkit where your capture files are located:

1. Launch the main menu: `python3 ddd_main_menu.py`
2. Select **Menu Option 4** - Configuration
3. Select **Manage Processing Locations**
4. Add your capture directory paths

You can add multiple locations (e.g., different drives or network shares).

### Check Dependencies

Verify all dependencies are correctly installed:

1. From the main menu, select **System**
2. Select **Check Dependencies**

This will verify that vhs-decode, tbc-video-export, FFmpeg, and other required tools are available.

It also checks the `ld-*` helper programs: it flags a copy outside the toolkit environment that hides the environment's own, and a copy that cannot start (for example one linked against a version of FFmpeg the system no longer has).

## Directory Structure

After setup, your toolkit directory will contain:

```
ddd-capture-toolkit/
├── config/                  # Configuration files
│   ├── config.json         # Main configuration
│   ├── processing_locations.json  # Your capture directories
│   ├── job_queue.json      # Persistent job queue
│   └── project_flags.json  # Per-project flag settings
├── external/               # Git submodules
│   ├── vhs-decode/        # VHS RF decoder
│   ├── ld-decode/         # LD-decode tools
│   ├── tbc-video-export/  # TBC to video converter
│   └── DomesdayDuplicator/ # DdD software
├── tools/                  # Additional tools
│   ├── audio-sync/        # Audio alignment scripts
│   └── timecode-generator/ # Test pattern generation
├── logs/                   # Log files
└── *.py                    # Main Python scripts
```

## Project File Naming

The toolkit uses a consistent naming convention. A project named `MyTape` will produce:

| Stage | File | Description |
|-------|------|-------------|
| Capture | `MyTape.lds` | Raw RF capture |
| Capture | `MyTape.flac` | Captured audio |
| Capture | `MyTape.json` | Capture metadata |
| Decode | `MyTape.tbc` | Time Base Corrected video |
| Decode | `MyTape.tbc.json` | TBC metadata (different from capture .json) |
| Compress | `MyTape.tbc.lz4` | Compressed TBC |
| Export | `MyTape_ffv1.mkv` | Lossless FFV1 video |
| Align | `MyTape_aligned.flac` | Synchronised audio |
| Final | `MyTape_final.mkv` | Final muxed output |

## Video Standard Detection

**PAL and NTSC are automatically detected** from the capture metadata JSON file. You don't need to manually specify the video standard - the toolkit reads it from the capture and applies the correct settings automatically.

## Next Steps

- [[Workflow Control Centre]] - Learn how to use the main processing interface
- [[Project Flags]] - Configure per-project options
- [[Segment Mode]] - Test with short segments before full processing
