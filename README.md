<h1 align="center">Deep Nostalgia Pro - Photo Animation Suite on Windows 10/11</h1>

<p align="center"><i>Deep Nostalgia Pro renders still portraits into short facial-motion video clips on Windows 10/11. This page documents system requirements, configuration paths, render modes, shortcuts, CLI flags, and fixes for the issues power users hit most often.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-06b6d4?style=flat&labelColor=1f2328" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Deep Nostalgia Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sunplus2002.github.io/deep-nostalgia-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Deep Nostalgia Pro maps a source motion template onto a single detected face in a still photograph and encodes the result to MP4 or GIF. The sections below cover the shipping build, its hardware expectations, and the settings administrators and archivists actually change.

### What It Does

The app detects faces, aligns a 3D landmark mesh, retargets motion from a bundled or user-supplied template, and writes a 5 to 20 second clip. Output is a silent video file; no source photo is modified in place.

### Who It Is For

Family historians, memorial slideshow editors, and digitization volunteers processing large scanned-photo collections. Batch workflows and the CLI matter more to this audience than one-off exports.

### What Ships in the Build

The installer bundles the render engine, 12 motion templates, the batch queue, the `dnpro-cli` helper binary, and a hardware probe. Model weights are downloaded on first launch unless the offline pack is present.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 (x64) |
| CPU | 4-core Skylake i5 or Ryzen 5 1600 | 8-core Ryzen 7 5800X or i7-12700 |
| RAM | 8 GB | 16 GB |
| GPU / display | DirectX 11, 2 GB VRAM | DirectX 12, 6 GB VRAM (CUDA optional) |
| Storage | 4 GB free, SSD for cache | 15 GB free NVMe |
| Face resolution | 200 px minimum face box | 512 px or larger face box |

## Key Features

* **Motion Templates** , retargets blink, smile, and head-turn sequences from 12 bundled presets onto the detected face.
* **Batch Queue** , processes folders of scans overnight and writes one clip per source image.
* **Face Alignment Preview** , overlays landmark mesh so misdetections are visible before rendering.
* **Tribute Slideshow Export** , emits clips with consistent duration and codec for direct import into editors.
* **Offline Model Pack** , runs detection and rendering without network access once installed.
* **CLI Helper** , drives batch rendering and template selection from scripts and scheduled tasks.
* **Metadata Sidecar** , writes a JSON file per clip recording template, confidence score, and source path.

## Configuration

| Path | Purpose |
| --- | --- |
| `%LOCALAPPDATA%\DeepNostalgiaPro\cache\` | Face mesh cache and decoded frame scratch |
| `%LOCALAPPDATA%\DeepNostalgiaPro\logs\` | Per-session render logs and hardware probe output |
| `%APPDATA%\DeepNostalgiaPro\settings.json` | User preferences, template favorites, recent projects |
| `%APPDATA%\DeepNostalgiaPro\templates\` | Custom motion templates imported by the user |
| `%PROGRAMDATA%\DeepNostalgiaPro\models\` | Shared model weights for all user accounts |
| `%PROGRAMDATA%\DeepNostalgiaPro\license.dat` | Machine-bound activation record |

| Setting | Default | Notes |
| --- | --- | --- |
| `render.engine` | `auto` | `auto`, `cuda`, or `cpu`; auto falls back to CPU when VRAM is under 4 GB |
| `render.outputFormat` | `mp4` | `mp4`, `webm`, or `gif` |
| `render.fps` | `25` | 15 to 30; lower values shrink file size |
| `render.template` | `gentle-smile` | Any bundled or imported template ID |
| `batch.parallelism` | `1` | Concurrent renders; raise only on 8 GB+ VRAM |
| `app.telemetry` | `off` | Anonymous crash counters only; no image data leaves the machine |
| `update.channel` | `stable` | `stable` or `beta`; beta enables new templates early |
| `log.level` | `info` | `error`, `info`, or `debug` |

## Engine Comparison

| Engine | Speed (1080p clip) | VRAM Use | Batch Parallelism | Best For |
| --- | --- | --- | --- | --- |
| CUDA | 3 to 5 sec | 3.5 GB | 2 to 4 workers | NVIDIA GPUs, large archives |
| DirectML | 6 to 9 sec | 4.0 GB | 2 workers | AMD and Intel GPUs |
| CPU (AVX2) | 45 to 90 sec | 1.2 GB | 1 worker | Laptops without discrete GPU |
| CPU (fallback) | 120+ sec | 800 MB | 1 worker | Legacy hardware, overnight runs |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Open photo or folder | `Ctrl+O` |
| Add files to batch queue | `Ctrl+Shift+O` |
| Start render of current image | `F5` |
| Start batch queue | `Ctrl+F5` |
| Cycle motion template forward | `Tab` |
| Cycle motion template backward | `Shift+Tab` |
| Toggle landmark mesh overlay | `M` |
| Copy clip path to clipboard | `Ctrl+Shift+C` |
| Open settings | `Ctrl+,` |
| Open log folder | `Ctrl+Shift+L` |
| Minimize to system tray | `Ctrl+H` |

## Command-Line Options

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--input` | path | Source image or folder to process |
| `--output` | path | Destination folder for rendered clips |
| `--template` | id | Motion template to apply; defaults to settings value |
| `--engine` | auto, cuda, directml, cpu | Force a render backend |
| `--format` | mp4, webm, gif | Output container format |
| `--fps` | 15 to 30 | Frames per second for the output clip |
| `--jobs` | integer | Batch parallelism; defaults to 1 |
| `--sidecar` | on, off | Emit JSON metadata next to each clip |

```bash
dnpro-cli --input "D:\scans\grandma" --output "D:\clips" --template gentle-smile --engine cuda --format mp4 --jobs 2
```

| Exit Code | Meaning |
| --- | --- |
| 0 | All images rendered successfully |
| 2 | No face detected in one or more inputs |
| 3 | GPU initialization failed, engine fell back or aborted |
| 4 | Output path not writable or disk full |
| 5 | License or activation check failed |

## Troubleshooting

### Render finishes but the face is warped or doubled

Landmark detection locked onto the wrong face in a group photo or a low-contrast scan.

1. Open the image and press `M` to show the mesh overlay before rendering.
2. If the mesh sits on the wrong face, crop the source so only the intended face remains, then re-import.
3. Raise the face box above 200 px by upscaling the scan externally.
4. Switch the template to a low-motion preset such as `gentle-smile` to reduce distortion.

### Batch queue stalls at 0 percent on the second job

CUDA context is being re-initialized because parallelism exceeds available VRAM.

1. Open Settings and set `batch.parallelism` to `1`.
2. Set `render.engine` to `directml` if the GPU is AMD or Intel.
3. Close other GPU consumers (browsers with hardware acceleration, video editors).
4. Restart the app and re-queue the folder.

### Output clips look stuttery in Windows Media Player

The default player cannot decode the chosen codec profile smoothly on older builds.

1. Re-render with `--fps 25` and `--format mp4`.
2. Confirm the output uses H.264 by checking the sidecar JSON `codec` field.
3. Play the clip in VLC or the modern Photos app to compare.
4. If artifacts persist, set `render.engine` to `cpu` and rerun to rule out GPU encode issues.

### First launch hangs at "Downloading models"

The offline pack is missing and the network is restricted by a proxy or firewall.

1. Confirm corporate firewall allows `cdn.deepnostalgiapro.example` on port 443.
2. Download the offline model pack from the vendor portal on a network-enabled machine.
3. Place the pack in `%PROGRAMDATA%\DeepNostalgiaPro\models\` before launch.
4. Set `update.channel` to `stable` and relaunch with `--engine cpu` to test detection only.

## FAQ

### Can I supply my own motion template?

Yes. Import a template from Settings or drop it into `%APPDATA%\DeepNostalgiaPro\templates\`, then select it via the template cycler or with `--template <id>` on the CLI. Custom templates are stored as folder bundles and appear in the same list as bundled presets.

### Does rendering alter or overwrite the original scanned photo?

No. Source images are opened read-only and only decoded into the cache folder. All output is written to the destination you specify, and a JSON sidecar records the original path for traceability.

### Why does a clip render on one machine but fail on another with exit code 3?

Exit code 3 indicates the selected engine could not initialize. Check `render.engine` in `settings.json` and either set it to `auto` or force `cpu`. CUDA builds require a compatible driver; DirectML requires GPU driver version 27.20 or newer.

## Notes

Deep Nostalgia Pro is an independent Windows application. Windows is a trademark of Microsoft Corporation. NVIDIA, AMD, and Intel are trademarks of their respective owners. Feature availability and render behavior can differ by driver version and installed model pack.