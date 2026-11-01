## DDD Capture Toolkit

**[[Home]]**

### Getting Started

* [[Quick Start]]
* [[Getting Started]]
* [[Decoders]]
* [[Pipeline Overview]]
* [[Architecture]]
* [[Workflow Control Centre]]

### Features

* [[Project Flags]]
* [[Segment Mode]]
* [[Audio Synchronisation]]
* [[VHS Timecode Calibration]]
* [[Compress Validation]]
* [[Checksums and Verification]]

### Internals

* [[Prioritisation and Queuing]]
* [[Progress Reporting]]
* [[Performance Benchmarks]]
* [[Benchmarking]]

### Reference

* [[Troubleshooting]]

---

### Quick Reference

**Workflow Commands:**
* `1D` - Decode project 1
* `1M` - Compress project 1
* `1E` - Export project 1
* `1A` - Align audio
* `1F` - Final mux
* `1X` - Project settings
* `1mv` - Validate compressed master (Tier 3)
* `hash 1` - Hash files lacking a recorded hash
* `check 1` - Re-hash and compare to log

**Key Features:**
* PAL/NTSC auto-detect
* Reverse field order (automatic)
* Segment testing mode
* Three-tier compress validation
* Automatic checksums + per-project validation log
