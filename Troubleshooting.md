# Troubleshooting

This page covers common issues and their solutions.

## Installation Issues

### "name 'Layout' is not defined"

The Rich library isn't properly installed or the wrong Python environment is active.

**Solution:**
```bash
conda activate ddd-capture-toolkit
python3 -c "from rich.layout import Layout; print('OK')"
```

If this fails, reinstall:
```bash
./setup.sh --uninstall --force && ./setup.sh
```

### Setup script fails

**Common causes:**
- Missing conda installation
- Network issues downloading packages
- Insufficient disk space

**Solutions:**
```bash
# Verify conda is installed
conda --version

# Clean and retry
./setup.sh --uninstall --force
./setup.sh

# Check disk space
df -h
```

### Setup stops and says a newer version is available

Your copy of the toolkit is behind its git remote. Run `git pull`, then run setup again. (`./setup.sh --no-update-check` skips the check.)

### Performance setup says Rust (cargo) was not found

Performance mode compiles vhs-decode's Rust extension. Install a Rust toolchain, then run setup again: `sudo dnf install rust cargo` (Fedora), `sudo apt install cargo rustc` (Debian/Ubuntu), `sudo pacman -S rust` (Arch), `brew install rust` (macOS), or see [rustup.rs](https://rustup.rs).

### Decode finishes with no frames ("completed without handling any frames")

For a `.ldf` or `.flac` capture this can mean the `ld-ldf-reader` helper cannot start, often an old copy outside the toolkit environment linked against an older FFmpeg. Run **System > Check Dependencies** (or `python3 check_dependencies.py`). It lists each `ld-*` helper and whether it is in the environment and able to start. Remove the stray copy with the tool that installed it (the report shows the command), or rebuild with `./setup.sh --performance`.

### vhs-decode not found

**Solution:**
```bash
# Check if it's in PATH
which vhs-decode

# If not found, verify submodules are initialised
git submodule update --init --recursive

# Re-run setup
./setup.sh
```

### tbc-video-export not found

The toolkit looks for tbc-video-export in several locations:
1. `tools/tbc-video-export.AppImage` (Easy mode)
2. Conda environment bin directory
3. `~/.local/bin/`
4. System PATH

**Solution:**
```bash
# Check if AppImage exists
ls -la tools/tbc-video-export.AppImage

# Or check conda environment
ls -la $CONDA_PREFIX/bin/tbc-video-export

# Re-run setup if missing
./setup.sh
```

## Processing Issues

### Decode is very slow

VHS decode is CPU-intensive. Typical speeds are 5-15 fps depending on hardware.

**Tips:**
- Use [[Segment Mode]] to test settings quickly
- Close other CPU-intensive applications
- Consider Performance Mode installation for 10-30% speedup

### Export fails with "no videoParameters"

The `.tbc.json` file is missing or corrupt.

**Solution:**
1. Check that decode completed successfully
2. Verify `ProjectName.tbc.json` exists and isn't empty
3. Re-run decode if necessary

**Important:** There are two JSON files:
- `ProjectName.json` - Capture metadata (NOT for export)
- `ProjectName.tbc.json` - TBC metadata (required for export)

### Export fails with "--reverse requires --no-dropout-correct"

You've manually added flags incorrectly. The toolkit handles this automatically.

**Solution:**
- Remove any manual flag additions
- Use the [[Project Flags]] UI (press `X` on a project)
- Enable "Reverse field order" through the UI
- The toolkit automatically handles the dropout correction pre-processing

### Job appears stuck

Jobs can appear stuck after a system restart or crash.

**Solution:**
```
clean 1e    # Clean stuck export job for project 1
clean 1d    # Clean stuck decode job for project 1
```

Then restart the job.

### Progress shows wrong ETA

If using [[Segment Mode]], ensure you're using the latest version. The ETA should reflect the segment length, not the full file.

**If ETA seems wrong:**
1. Cancel the current job
2. Ensure segment configuration is correct
3. Restart the job

### Step fails immediately with "Output file already exists"

If a previous run of a step (decode, export, align, final-mux) crashed, was killed, or otherwise terminated abnormally, it may have left a partial or zero-byte output file on disk. The next attempt to run that step refuses to proceed because the output path already exists.

**Symptoms:**
- Job fails almost instantly
- Error message in the log: `Output file already exists: <path>`
- The file in question is often 0 bytes (or much smaller than expected)

**Why this happens:**
Each pipeline step checks for an existing output file before running. The check doesn't distinguish between "a real previous successful run" and "a broken leftover from a failed run", so any file in the way blocks the new run.

**Workaround:**
1. Identify the offending file from the error message in the job's error output (or `workflow_debug.log`, if you started with debug logging on; see [Log Files](#log-files))
2. Delete it manually:
   ```bash
   ls -la /path/to/ProjectName_final.mkv       # confirm it's the suspect (often 0 bytes)
   rm /path/to/ProjectName_final.mkv
   ```
3. Re-run the step

This affects decode (`<name>.tbc`), export (`<name>_ffv1.mkv`), align (`<name>_aligned.flac`), and final-mux (`<name>_final.mkv`) equally — any of them can leave a ghost file behind.

**Future:** a prompt-to-overwrite UX is on the roadmap but not yet implemented (the Rich live display in the Workflow Control Centre makes it non-trivial). Until then, the manual delete workaround is the workflow.

### "Job was interrupted" error

The toolkit detected a job that was running but has no active process.

**Causes:**
- System restart during processing
- Process crashed
- Manual termination

**Solution:**
1. Check if output files were created (may be partial)
2. Clean the stuck job: `clean 1d`
3. Restart the job

## Audio Issues

### Audio alignment fails

**Common causes:**
- Missing `.tbc.json` file (decode didn't complete)
- Missing audio file (`.flac`)
- Corrupt metadata

**Solutions:**
```bash
# Verify files exist
ls -la /path/to/project/ProjectName.tbc.json
ls -la /path/to/project/ProjectName.flac

# Check TBC JSON isn't empty
wc -l /path/to/project/ProjectName.tbc.json
```

### VhsDecodeAutoAudioAlign.exe not found

On Linux/macOS, this tool runs via Mono.

**Solution:**
1. Download from [vhs-decode releases](https://github.com/oyvindln/vhs-decode/releases) or [GitLab](https://gitlab.com/wolfre/vhs-decode-auto-audio-align)
2. Place in `tools/audio-sync/VhsDecodeAutoAudioAlign.exe`
3. Ensure Mono is installed: `sudo apt install mono-runtime`

### Audio drifts despite alignment

**Possible causes:**
- Captures weren't from the same playback
- Missing Clockgen Lite modification
- Corrupt timing data

**Solutions:**
- Verify you captured RF and audio from the same tape playback
- Consider installing Clockgen Lite for best results
- Re-decode and re-align

## Display Issues

### Terminal display is garbled

The Rich library may not be compatible with your terminal.

**Solutions:**
- Try a different terminal emulator
- Set `TERM=xterm-256color`
- Fall back to simple display mode

### Can't see progress bars

Ensure your terminal supports Unicode characters and 256 colours.

```bash
echo -e "\u2588\u2591"  # Should show █░
```

If not, configure your terminal for UTF-8 support.

## Log Files

Check log files for detailed error information:

```bash
# Job queue log
cat logs/job_queue.log

# Workflow debug log (only written with DDD_WORKFLOW_DEBUG=1, see below)
cat workflow_debug.log

# Tail logs in real-time
tail -f logs/job_queue.log
```

### Workflow debug log (`DDD_WORKFLOW_DEBUG=1`)

`workflow_debug.log` is **off by default**. It records what the Workflow Control Centre sees on every refresh: each job in the queue history and its status, how each matrix cell was worked out, and progress parsing. It's very verbose, adding several megabytes per session, and writing it costs noticeable CPU, so turn it on only while you're chasing a problem with the control centre.

Start the toolkit with the variable set:

```bash
DDD_WORKFLOW_DEBUG=1 python3 ddd_main_menu.py
```

The log is written to `workflow_debug.log` in the toolkit directory, the directory you launched from. It's cleared each time the control centre opens. Start the toolkit normally again to turn it off.

## Configuration Reset

If configuration becomes corrupt:

```bash
# Backup current config
cp -r config config.backup

# Reset specific configs
rm config/job_queue.json      # Reset job queue
rm config/project_flags.json  # Reset project flags
rm config/capture_segment.json # Reset segment mode

# Full reset (keeps processing locations)
rm config/job_queue.json config/project_flags.json config/capture_segment.json
```

## Getting Help

If you can't resolve an issue:

1. Check the log files for specific error messages
2. Search existing GitHub issues
3. Open a new issue with:
   - Error message
   - Steps to reproduce
   - Relevant log excerpts
   - System information (OS, Python version, etc.)

Report issues at: https://github.com/yourname/ddd-capture-toolkit/issues
