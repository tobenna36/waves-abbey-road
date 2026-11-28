<h1 align="center">Waves Abbey Road - Analog Studio Emulation Suite on Windows 10/11</h1>

<p align="center"><i>Mixes multitrack sessions through emulations of the legendary Abbey Road consoles, tape machines and plate reverbs on Windows 10 and 11. This page documents the plugin chain, transport and render settings, file paths and troubleshooting for producers and mix engineers.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-3178c6?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Waves Abbey Road on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://tobenna36.github.io/waves-abbey-road/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Waves Abbey Road is a collection of studio emulation plugins that apply console saturation, tape compression and plate reverb to individual tracks or full mix buses inside a Windows host. The sections below document the processing chain, host requirements and resolution steps for common driver and authorization faults.

### What It Does

Processes drums, guitars and vocals through modeled channel strips, sends buses to a plate reverb emulation, and applies tape saturation at mixdown. Each module runs as a VST3/AU-compatible insert, so it slots into an existing signal path rather than requiring a separate render pass.

### Who It Is For

Mix engineers, producers and mastering assistants who already run a DAW on Windows and want Abbey Road-styled coloration without hardware. Power users managing multiple sessions will spend most time in the configuration and command-line sections below.

### What Ships in the Build

The installer bundles the channel strip, tape and plate modules plus the offline setup utility used to validate and register the plugin cache. Licenses are managed through Waves Central rather than an in-app account.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (build 19044) | Windows 11 23H2 |
| CPU | 4-core x86-64, SSE4.2 | 8-core x86-64, AVX2 |
| RAM | 8 GB | 16 GB or more |
| GPU / display | DirectX 11, 1280x720 | DirectX 12, 1920x1080 or higher |
| Storage | 4 GB free on system drive | 12 GB free SSD, samples cached |
| Host / plugin format | VST3 or AAX host, 64-bit | VST3 host with sidechain support |

## Key Features

* **Channel Strip Emulation** , models the console input path with preamp drive, EQ and dynamics in one insert.
* **Tape Saturation** , adds harmonic compression and wow/flutter control across the mix bus.
* **Plate Reverb Send** , places the modeled plate on an auxiliary return with decay and pre-delay knobs.
* **Oversampling Control** , runs the internal chain at 2x or 4x to reduce aliasing on driven signals.
* **Session Recall** , restores per-instance parameter states from the host project file on reopen.
* **Offline Validation** , scans the plugin cache and reports missing or mismatched module versions.
* **Sidechain Input** , accepts an external key for ducking and gated saturation on drums.
* **Metering Readout** , displays input, output and gain-reduction levels in the plugin footer.

## Configuration

| Path | Purpose |
|---|---|
| `%PROGRAMDATA%\Waves\Abbey Road\plugins.cache` | Plugin inventory scanned by the host at startup |
| `%APPDATA%\Waves\Abbey Road\presets` | User presets saved from the plugin toolbar |
| `%LOCALAPPDATA%\Waves\Abbey Road\logs` | Session logs for validation and render diagnostics |
| `%LOCALAPPDATA%\Waves\Abbey Road\config.json` | Per-user settings for oversampling, theme and updates |
| `%PROGRAMDATA%\Waves\Central\licenses` | Machine license files applied by Waves Central |
| `%APPDATA%\Waves\Abbey Road\keybinds.json` | Custom shortcut mapping for transport and bypass |

| Setting | Default | Notes |
|---|---|---|
| Oversampling | 2x | Raise to 4x for driven tape or console modules |
| Update channel | Stable | Switch to Beta only on non-critical machines |
| Telemetry | Enabled | Disable to stop anonymous usage reporting |
| Log level | Info | Set to Debug when filing a support ticket |
| Auto-start helper | Disabled | Enables tray utility at Windows sign-in |
| Preset sync | Local only | Cloud sync requires a Waves account |
| Bypass on load | Off | Forces plugin to load inactive until transport starts |

## Engine Comparison

| Engine | Latency (samples) | CPU load per instance | Aliasing floor | Best for |
|---|---|---|---|---|
| Console strip | 32 | Medium | -96 dB | Tracking drums and guitars |
| Tape module | 64 | High | -104 dB | Mix bus coloration |
| Plate reverb | 128 | Medium | -90 dB | Aux sends on vocals |
| Full chain (2x) | 224 | Very high | -108 dB | Mastering pass |
| Full chain (4x) | 448 | Extreme | -118 dB | Critical final render |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Bypass focused plugin | `Ctrl+B` |
| Open plugin UI from mixer | `Ctrl+Shift+P` |
| Toggle oversampling | `Ctrl+Shift+O` |
| Save preset | `Ctrl+S` |
| A/B compare settings | `Ctrl+Alt+A` |
| Reset all parameters | `Ctrl+Shift+R` |
| Show tray helper | `Win+Alt+W` |
| Copy current settings to clipboard | `Ctrl+C` in plugin header |
| Paste settings into another instance | `Ctrl+V` in plugin header |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--validate` | none | Scans the plugin cache and reports mismatches |
| `--preset` | path | Loads a preset file at helper launch |
| `--oversample` | 2 or 4 | Forces the oversampling factor for validation renders |
| `--log-level` | info, debug, warn | Sets verbosity for the helper process |
| `--no-telemetry` | none | Disables anonymous usage reporting for this run |
| `--register` | path | Applies a machine license file to the local store |
| `--render-check` | path | Renders a short test tone and prints peak levels |
| `--silent` | none | Suppresses the tray notification after validation |

```bash
abbeyroad-helper.exe --validate --oversample 4 --log-level debug --no-telemetry
```

| Exit Code | Meaning |
|---|---|
| 0 | Validation completed, cache consistent |
| 2 | Plugin cache mismatch found |
| 3 | License file missing or rejected |
| 4 | Host driver or audio device unavailable |
| 5 | Render check exceeded expected peak |

## Troubleshooting

### Plugin not listed in host

Host shows an empty or partial Abbey Road folder after install.

1. Open a terminal and run `abbeyroad-helper.exe --validate` to confirm the cache is present.
2. Verify `%PROGRAMDATA%\Waves\Abbey Road\plugins.cache` exists and was written after the last install.
3. Rescan plugins in the host, then restart the host before testing a session.
4. If still missing, confirm the host runs 64-bit and supports VST3.

### Audio dropouts during playback

Crackles or buffer underruns appear once tape or console modules are driven hard.

1. Lower oversampling to 2x from the plugin header.
2. Raise the host audio buffer to 512 or 1024 samples.
3. Disable sidechain inputs on instances that do not require them.
4. Check CPU load in Task Manager and close other DSP-heavy applications.

### License error on launch

The helper reports a missing or rejected license file at startup.

1. Open Waves Central and sign in with the licensed account.
2. Rescan and reapply the machine license to the current device.
3. Confirm `%PROGRAMDATA%\Waves\Central\licenses` contains a current file.
4. Restart the helper service from the tray menu.

### Reverb tail cut off on render

Plate tail truncates when bouncing a session offline.

1. Increase the render tail length in the host export dialog.
2. Set the plate decay within the plugin to fit the song section.
3. Bounce the aux return as a separate stem to verify the tail.
4. Re-run `--render-check` with a test tone to confirm no peak clipping.

## FAQ

### Why does the console strip sound different between sessions?

The strip reads its drive curve from the preset saved in the host project, so a different preset file or a host that fails to restore state will shift the tone. Keep presets in `%APPDATA%\Waves\Abbey Road\presets` and confirm the host restores plugin state on reopen.

### Can the tape and plate modules run on separate buses?

Yes. Each module installs as its own insert and can be placed on any bus the host exposes. Put tape on the mix bus and plate on an auxiliary return to replicate a classic send structure.

### How do I move installed plugins to another Windows machine?

Copy the presets folder and the license file from the paths in the Configuration section, then run `abbeyroad-helper.exe --register` with the copied license on the target machine before opening the host.

## Notes

Waves Abbey Road is a product of Waves Audio Ltd. Abbey Road Studios and related marks are trademarks of their respective owners. This page documents the Windows build only. Plugin behavior varies with the host DAW and audio device driver.