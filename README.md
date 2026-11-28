<h1 align="center">Hasselblad Phocus 3 - RAW Tethered Capture Suite on Windows 10/11</h1>

<p align="center"><i>Phocus 3 is Hasselblad's official RAW processing and tethered capture application for Windows workstations. Photographers and studio operators use it to import 3FR/FFF files, apply lens corrections and color adjustments, and export museum-grade TIFF or JPEG deliverables. This page documents requirements, configuration paths, shortcuts, CLI helpers, and fixes for common Windows 10/11 issues.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-2ea44f?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Hasselblad Phocus 3 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://kirill-pro4575.github.io/hasselblad-phocus-3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#format-comparison">Format Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Phocus 3 is the reference RAW pipeline for Hasselblad digital backs and X-system bodies, combining tethered capture, non-destructive RAW development, and batch export in one desktop application.

### What It Does
Reads native 3FR and FFF RAW containers, applies Hasselblad's built-in lens correction profiles, decodes HNCS color, and renders output to TIFF, JPEG, or PNG using either the camera-native look or a custom adjustment stack.

### Who It Is For
Studio shooters tethering an H6D or X2D to a Windows workstation, retouchers needing exact color fidelity for print proofs, and digital techs who deliver graded TIFFs to clients in the same session.

### What Ships in the Build
The Windows installer bundles the Phocus 3 capture engine, the Hasselblad Natural Colour Solution profiles, lens correction database for HC/HCD/XCD lenses, and a headless export helper (`phocus-cli.exe`) for scripted batch jobs.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 (64-bit) |
| CPU | Intel Core i5 8th gen / AMD Ryzen 5 2600 | Intel Core i7 12th gen / Ryzen 7 5800X |
| RAM | 16 GB | 32 GB or more for 100MP 3FR stacks |
| GPU / Display | 1920x1080, GPU with 2 GB VRAM | 2560x1440 or 4K, 4 GB VRAM, hardware-accelerated OpenGL |
| Storage | 20 GB free on system SSD, 1 TB scratch | NVMe SSD scratch dedicated to tethered capture |
| Tethered capture | USB 3.0 port (Type-C on X-system) | Dedicated USB 3.2 host controller, no hub |

## Key Features

* **Tethered Capture** , streams live sensor preview from an H6D, X1D II, or X2D over USB and writes 3FR files directly to the selected session folder.
* **Lens Correction Profiles** , applies distortion, vignetting, and lateral CA corrections built from the attached XCD or HCD lens metadata.
* **HNCS Color Pipeline** , renders RAW through Hasselblad Natural Colour Solution with selectable reproduction modes (Repro, Portrait, Landscape, Product).
* **Layer-Based Adjustments** , stacks curve, levels, clarity, and HSL layers non-destructively per image or per batch.
* **Batch Export Queue** , renders selected variants to 8-bit or 16-bit TIFF, JPEG, or PNG at user-defined scaling and sharpening.
* **Focus Peaking and Histogram** , overlays edge enhancement and per-channel clipping in the viewer during tethered focus pulls.
* **Session Templates** , persists capture folders, naming tokens, and output presets into reusable `.phsession` templates.
* **Version Comparison View** , shows side-by-side variants with delta indicators for exposure and white balance.

## Configuration

| Path | Purpose |
|------|---------|
| `%LOCALAPPDATA%\Hasselblad\Phocus3\` | Per-user cache, thumbnail cache, and scratch renders |
| `%APPDATA%\Hasselblad\Phocus3\Preferences.xml` | User preferences, panel layout, and default color settings |
| `%APPDATA%\Hasselblad\Phocus3\Presets\` | Saved adjustment presets and export recipes |
| `%PROGRAMDATA%\Hasselblad\Phocus3\LensProfiles\` | Shared lens correction database (HCD, XCD, HC profiles) |
| `%PROGRAMDATA%\Hasselblad\Phocus3\Logs\` | Application and capture engine logs, rotated per session |
| `%USERPROFILE%\Pictures\Phocus Sessions\` | Default root for tethered capture sessions |

| Setting | Default | Notes |
|---------|---------|-------|
| Capture destination | `%USERPROFILE%\Pictures\Phocus Sessions` | Change per session or override in the session template |
| Update channel | Stable | Toggle to Beta under Preferences, Updates |
| Hardware acceleration | On | Disable if the viewer shows black frames with older NVIDIA drivers |
| Log level | Info | Raise to Debug to diagnose USB capture drop-outs |
| Sharpening on export | Off | Enable per export recipe for print deliverables |
| Auto-naming tokens | `{Date}_{Session}_{Counter}` | Editable in the capture panel |
| Telemetry | Disabled | Opt-in toggle, no data sent by default |

## Format Comparison

| Format | Bit Depth | Typical Size (100MP) | CPU Load During Export | Best For |
|--------|-----------|----------------------|------------------------|----------|
| 3FR (RAW) | 16-bit | 210 MB | N/A (capture only) | Archival and reprocessing |
| FFF (3F legacy) | 16-bit | 210 MB | N/A (legacy) | Older Hasselblad back compatibility |
| TIFF 16-bit | 16-bit | 600 MB | High, longest render | Print proofs and client delivery |
| TIFF 8-bit | 8-bit | 300 MB | Medium | Retouching handoff |
| JPEG (max quality) | 8-bit | 45 MB | Low, fastest | Web proofs and quick review |
| PNG 16-bit | 16-bit | 540 MB | Medium | Lossless compositing work |

Pick TIFF 16-bit for print, JPEG for client proofs, and keep 3FR as the master file for any re-grade.

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Capture frame (tethered) | `Space` |
| Open import dialog | `Ctrl+I` |
| Export selected variants | `Ctrl+E` |
| Toggle focus peaking | `Ctrl+Shift+F` |
| Toggle clipping overlay | `Ctrl+Shift+C` |
| Clone variant | `Ctrl+D` |
| Compare selected images | `Ctrl+Shift+Enter` |
| Reset all adjustments | `Ctrl+Shift+R` |
| Zoom to fit | `Ctrl+0` |
| Open Preferences | `Ctrl+,` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--session` | path | Point the CLI at an existing `.phsession` file or session folder |
| `--export` | `tiff16` / `tiff8` / `jpeg` / `png16` | Select the render output format |
| `--quality` | 1-100 | JPEG quality when `--export jpeg` is used |
| `--resize` | `WxH` | Resize output to the given bounding box, preserving aspect |
| `--preset` | name | Apply a saved adjustment preset by name from `%APPDATA%\Hasselblad\Phocus3\Presets` |
| `--output` | path | Destination folder for rendered files |
| `--recursive` | none | Walk subfolders of the session and render all 3FR/FFF files |
| `--loglevel` | `info` / `debug` | Override log verbosity for the CLI run |

```
phocus-cli.exe --session "C:\Capture\Studio_A.prsession" --export tiff16 --preset "Client_Proof_v3" --output "D:\Deliverables\Studio_A" --recursive --loglevel info
```

| Exit Code | Meaning |
|-----------|---------|
| `0` | All selected files rendered successfully |
| `2` | One or more files failed to decode |
| `3` | Preset or session file not found |
| `4` | Output path not writable |
| `5` | USB capture stream unavailable (helper not running) |

## Troubleshooting

### Tethered camera not detected over USB
Phocus 3 shows "No camera attached" even though the body is powered and connected.
1. Use a USB 3.0 or USB-C data cable, not a charge-only cable.
2. Connect directly to a rear I/O port, not through a hub or front-panel header.
3. On X2D bodies, set the USB mode in the camera menu to "Tethered" rather than "Mass Storage".
4. Restart the Hasselblad Capture Service in `services.msc` before relaunching Phocus 3.

### Black preview or flickering in the viewer
Live view fails while capture still works, usually tied to GPU acceleration.
1. Open Preferences, Performance, and disable Hardware Acceleration.
2. Update the NVIDIA or AMD driver to the current Studio or Pro branch.
3. If the issue persists, add `Phocus3.exe` to the GPU vendor's application profile list.
4. Restart Phocus 3 and re-enable acceleration only after confirming stability.

### Export stalls at 99 percent
Batch export hangs on the last file, often due to a locked destination or I/O queue.
1. Confirm the output folder is not open in Explorer with a thumbnail lock.
2. Delete the stale entries under `%LOCALAPPDATA%\Hasselblad\Phocus3\cache\export\`.
3. Exclude the destination drive from real-time antivirus scanning.
4. Re-run the export using `phocus-cli.exe` with `--loglevel debug` to identify the blocked file.

### Color looks shifted versus camera LCD
Rendered TIFFs do not match the in-camera JPEG preview.
1. Confirm the color space in Preferences is set to the intended output (sRGB or Adobe RGB).
2. Verify the HNCS reproduction mode used on export matches the one set on the camera.
3. Check that the display ICC profile is assigned and that Phocus 3 is not overriding it.
4. Rebuild the lens correction cache from Preferences, Database, if a newly attached lens is missing a profile.

## FAQ

### Why does Phocus 3 refuse to open my FFF file from an older back?
FFF files from pre-H4D backs require the legacy plugin that ships separately in the installer's `Legacy` folder. Install it, then reopen the file; Phocus 3 will convert the FFF to an internal 3FR wrapper without touching the original.

### Can I run the capture engine on one workstation and the edits on another?
Yes. Session folders are portable, and the CLI helper can be scripted on a second machine pointed at the shared session path. The editing workstation does not need the camera connected, only read access to the capture folder and the same lens profile database version.

### Why is the export time so much longer than my last version?
Phocus 3 increased default sharpening sampling on 100MP files. Open the export recipe, disable Output Sharpening, and switch to TIFF 8-bit for proofing passes; full 16-bit TIFF renders at 100MP will realistically take 20 to 45 seconds per frame on SSD scratch.

## Notes

Hasselblad, Phocus, HNCS, XCD, HCD, and HC are trademarks of Hasselblad AB. This page documents Phocus 3 on Windows 10/11 only. Feature availability and file support depend on the camera body and firmware in use.