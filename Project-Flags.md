# Project Flags

Per-project flags let you change decode, export, audio, and compress options on a per-tape basis. Useful when different tapes need different processing — a black-and-white home movie wants different settings than a colour recording, a tape with an out-of-spec field order needs handling, and so on.

## Accessing project flags

In the [[Workflow Control Centre]], type the project number followed by `X`:

```
1X    # open flags dialog for project 1
3X    # open flags dialog for project 3
```

The dialog has five pages, navigated with arrow keys:

| Page | Title | Purpose |
|---|---|---|
| 1 | Decode flags | `vhs-decode` options |
| 2 | Export flags | `tbc-video-export` options |
| 3 | Audio flags | Final-mux audio resample / format overrides |
| 4 | Compress flags | Post-compress validation toggles |
| 5 | Segment configuration | Partial decode/export for testing (see [[Segment Mode]]) |

## Flag indicator

Projects with any custom flags show `[X]` in the matrix's **Flags** column:

```
│ 3  │ HomeMovies   │  ✓ VAL  │  ✓ VAL  │  ✓ VAL  │  ✓ VAL  │ READY  │   —   │ [X] │
```

## Page 1 — Decode flags

The options of the chosen decoder (see [[Decoders]]); the page title names it. `no_resample` and `ire0_adjust` are **on by default for all projects**. You can turn `ire0_adjust` off per-project. The same list serves both decoders, and the **CLI** columns show how each spells it. A setting the chosen decoder does not have is **greyed out** (`[-]`) and cannot be toggled; one it always applies is shown on and **locked**.

| Flag (config key) | `vhs-decode` | `tape-decode` | Default | Effect |
|---|---|---|---|---|
| `no_resample` | `--no_resample` | always on | **on** | Disable internal resampling. |
| `ire0_adjust` | `--ire0_adjust` | `--ire0-adjust` | **on** | Adjust black level to IRE 0. |
| `skip_chroma` | `--skip_chroma` | built in | off | Skip chroma decoding entirely. Faster decode for B&W sources. |
| `non_linear_deemphasis` (NLD) | `--non_linear_deemphasis` | `--nldeemp` | off | Anti-ringing: clip luma overshoots after demodulation. Reduces ringing on sharp edges; can soften luma slightly. |
| `sub_deemphasis` (SD) | `--sub_deemphasis` | `--subdeemp` | off | Anti-ringing alternative to NLD. Often cleaner chroma side-effects than NLD on consumer 80s sources. Don't enable both. |
| `high_boost` (float) | `--high_boost N` | `--high-boost N` | off | Luma high-frequency boost multiplier during demod. Off uses the tape-format profile default. `>1` sharpens (more ringing); `<1` softens (less). |
| `sharpness` (int) | `--sharpness N` | `--sharpness N` | off | Crude post-demod sharpness filter, 0–100. Experiment with low values (10–30) for subtle detail enhancement. |
| `nodd` | `--nodd` | `--no-dod` | off | Disable dropout detection. |
| `chroma_trap` | `--chroma_trap` | `--chroma-trap` | off | Apply a chroma trap to the luma path. |
| `y_comb` | `--y_comb` | `--y-comb` | off | Luma comb filter with the default clamp. |
| `no_comb` | `--no_comb` | `--no-comb` | off | Disable the chroma comb filter. |
| `fm_audio_notch` | `--fm_audio_notch` | `--fm-audio-notch` | off | Notch out the FM audio carriers; removes wave-like patterns some decks leave. |
| `enable_dc_offset` | `--enable_dc_offset` | `--enable-dc-offset` | off | Apply detected RF DC-offset correction. |
| `disable_phase_correction` | `--disable_phase_correction` | `--disable-phase-correction` | off | Disable chroma phase correction. |
| `disable_burst_hsync` | `--disable_burst_hsync` | `--disable-burst-hsync` | off | Disable burst-based horizontal sync correction. |
| `ntscj` | `--ntscj` | `--ntscj` | off | Treat NTSC black level as 0 IRE (Japanese NTSC). |

Settings with a number (`high_boost`, `sharpness`) cannot be entered on this screen. Set their values in `config/project_flags.json`.

**Free-form parameters** for a decode (the "additional parameters" field) can be written in either decoder's spelling; the toolkit rewrites the ones it knows for the chosen decoder, reports one the decoder lacks, and passes anything else to the decoder unchanged.

**Note on field order:** neither decoder has a `--reverse` flag. Field-order correction happens at export time only. See [Field-order reversal](#field-order-reversal) below.

## Page 2 — Export flags

`tbc-video-export` options. All default to off.

| Flag (config key) | CLI passthrough | Effect |
|---|---|---|
| `luma_only` | `--luma-only` | Output luma (B&W) video only; skips chroma processing. Use together with `skip_chroma` for B&W sources. |
| `letterbox` | `--letterbox` | Add letterboxing to the output. |
| `field_order_bff` | `--field-order bff` | **Fast** field-order reverse — tags the output as BFF so players/NLEs present fields in the correct order. No temp file, works *with* dropout correction. Try this first if you need reverse. |
| `fix_reverse` | `--reverse` | **Slow** field-order reverse — byte-level swap via an `ld-dropout-correct --reverse` pre-pass. Creates a temp file roughly the size of the source `.tbc`. Use only if a downstream tool ignores BFF metadata. The toolkit transparently handles the required `--no-dropout-correct` sequencing for `tbc-video-export`. |
| `bw` | `--bw` | Force B&W output even if the source is colour. |
| `no_dropout_correct` | `--no-dropout-correct` | Disable dropout correction. |
| `chroma_decoder` (choice) | `--chroma-decoder X` | Override the chroma decoder. Off uses PAL2D for PAL S-Video / NTSC2D for NTSC S-Video. Choices: `PAL2D`, `TRANSFORM2D`, `TRANSFORM3D`, `NTSC1D`, `NTSC2D`, `NTSC3D`, `NTSC3DNOADAPT`. TRANSFORM 2D/3D give cleaner chroma in some cases but can expose mottling in saturated reds. |
| `chroma_gain` (float) | `--chroma-gain N` | Pre-encoding chroma gain multiplier. Off uses 1.0. Saturation tweaks are usually better in your NLE / colour grader; this is mainly useful for normalising saturation across decoder comparisons. |

## Page 3 — Audio flags

Final-mux audio options. These override the system-wide defaults configured in **VHS-Decode menu → Performance Settings**:

- Default resample rate: `96000`
- Default audio format: `flac`

Off (unset) on a per-project flag means "use the system default". Set the per-project flag to override.

| Flag (config key) | Value | Effect |
|---|---|---|
| `resample_target` | `none` / `48000` / `96000` / `192000` | Per-project override of the resample rate. `none` keeps the Clockgen-Lite native 78125 Hz (most NLEs reject this); `96000` is the closest standard above 78125 and is recommended. |
| `audio_format` | `flac` / `wav` | Per-project override of the audio codec. `flac` is lossless+compressed (no size limit); `wav` is lossless+uncompressed (classic 4 GB limit, gets hit on long tapes at 24-bit/78125 Hz — see [[Audio Synchronisation]]). |

### Legacy boolean overrides

These two flags exist only for backwards compatibility with old project configs that set them explicitly. Don't enable them on new projects — use `resample_target` and `audio_format` above instead.

| Flag (config key) | Effect |
|---|---|
| `resample_48k` | Legacy: forces 48 kHz resample. Downsamples below the captured 78125 Hz which *loses data*. Honoured only if explicitly set. |
| `output_wav` | Legacy: forces WAV output. Honoured only if explicitly set. |

## Page 4 — Compress flags

`lds-compress` validation toggles. These don't change how the compress itself runs — they control how thoroughly the toolkit checks that the resulting `.ldf` is complete before marking the compress successful.

| Flag (config key) | Default | Effect |
|---|---|---|
| `flac_integrity_check` | **on** | After compress completes, auto-queue a `compress-validate` job that streams the `.ldf` through `ld-ldf-reader` to verify every FLAC frame's CRC decodes cleanly end-to-end (Tier 2). Catches silent partial-compress failures that the always-on structural seek check (Tier 1) can miss. Slow (minutes to tens of minutes depending on capture length) but on by default — losing your source `.lds` to a bad compress is much worse than waiting. Automatically superseded by `auto_tier3_validate` when that's on (Tier 3 does Tier 2's work too). |
| `auto_tier3_validate` | inherits global (system default **on**) | Per-project override of the global Auto Tier 3 setting. When on, the toolkit auto-runs **Tier 3** (`.ldf`-vs-`.lds` sample-count comparison — same check as the manual `1mv` command) immediately after a successful compress. On PASS, the `.ldf.validated` sidecar appears and the source `.lds` becomes safely deletable with no further user action. Configure the system default via VHS-Decode menu → Performance Settings → Toggle Auto Tier 3 validate. If the `.lds` is missing when compress finishes, Tier 3 is skipped with a loud warning in the project's `_validation.log` — there is no silent fallback to a lesser check. |

See [[Compress Validation]] for the full three-tier model: always-on structural seek check (Tier 1) + toggleable end-to-end FLAC integrity (Tier 2, `flac_integrity_check`) + `Nmv` full sample-count check (Tier 3, run manually or auto via `auto_tier3_validate`).

## Page 5 — Segment configuration

Configure partial decode/export for testing. See [[Segment Mode]] for full coverage.

| Preset | Effect |
|---|---|
| First 30 seconds | Quick decode test. |
| First 1 / 2 / 5 minutes | Progressively longer tests. |
| Custom | Enter start time and duration. |
| Clear | Remove segment configuration (process the full capture). |

## Field-order reversal

`vhs-decode` does **not** support `--reverse` — reversal must happen at export time. The toolkit offers two ways to do it, on the Export flags page:

### Option A — `field_order_bff` (fast, metadata only)

Tags the output container as BFF (bottom-field-first). Players and NLEs that honour the metadata then present fields in the right order. No temp file, runs alongside dropout correction, no extra disk space needed. **Try this first.**

### Option B — `fix_reverse` (slow, byte-level)

Rewrites the data via an `ld-dropout-correct --reverse` pre-pass into a temp `.tbc` (roughly the size of the source). Used by `tbc-video-export --reverse`, which in turn requires `--no-dropout-correct`; the toolkit handles that sequencing automatically. Use only if a downstream tool ignores BFF metadata and you genuinely need the bytes in the other order.

### How to tell if you need reverse

1. Decode a short segment (use [[Segment Mode]]) without any reverse flag.
2. Open the resulting `.tbc` in `ld-analyse`.
3. Look for combing / interlacing artifacts on motion.
4. Toggle `View → Reverse field order` in `ld-analyse`.
5. If toggling makes it look better, you need reverse — try `field_order_bff` on the export step first; fall back to `fix_reverse` only if a downstream tool can't honour the metadata.

## B&W source workflow

For black-and-white source material:

1. **Decode**: enable `skip_chroma` — skips chroma decoding, faster decode.
2. **Export**: enable `luma_only` — outputs B&W only, no chroma processing.

Enabling `bw` on export alone (without the decode flag) also produces B&W output but wastes time doing chroma decoding that the export then discards.

## Flag configuration storage

Flags are stored in `config/project_flags.json`. Example:

```json
{
  "version": 1,
  "projects": {
    "HomeMovies": {
      "decode": {
        "skip_chroma": true
      },
      "export": {
        "luma_only": true
      }
    },
    "WeddingTape": {
      "export": {
        "field_order_bff": true
      }
    },
    "Pokeno Church Burning": {
      "compress": {
        "flac_integrity_check": false
      }
    }
  }
}
```

You can edit this file directly if needed — the keys are the config-key column in the tables above — but the dialog is the recommended way.

## Tips

1. **Test first** — use [[Segment Mode]] to test new flag combinations on a 30-second to 2-minute segment before committing to a multi-hour run.
2. **B&W tapes** — enable both `skip_chroma` (decode) **and** `luma_only` (export). Enabling only one does extra work.
3. **Field order** — try `field_order_bff` before `fix_reverse`; the metadata-only path is much faster and uses no extra disk.
4. **`[X]` indicator** — the matrix's Flags column tells you which projects have anything customised.
5. **Defaults are sensible** — the three on-by-default decode flags (`no_resample`, `recheck_phase`, `ire0_adjust`) and the on-by-default `flac_integrity_check` exist because they're nearly always the right answer. Disable only if you have a concrete reason.
6. **System-wide vs per-project** — audio resample rate and format have system-wide defaults in **VHS-Decode menu → Performance Settings**; the per-project audio flags override per-project only.

## Related pages

- [[Workflow Control Centre]] — where the `X` dialog lives
- [[Segment Mode]] — page 5 of the dialog in detail
- [[Audio Synchronisation]] — context for the audio-flags resample/format choices
- [[Compress Validation]] — what the compress `flac_integrity_check` flag actually gates
