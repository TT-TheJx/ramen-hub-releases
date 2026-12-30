# Ramen Hub

**An essential After Effects extension and companion Windows app for video editors.**

Ramen Hub brings everyday video tools into one compact workspace so you can spend more time editing and less time switching between apps.

[**Download the latest release**](https://github.com/TT-TheJx/ramen-hub-releases/releases/latest)

## What can it do?

| Tool | What it does |
| --- | --- |
| **Interpolate** | Generates extra frames with RIFE for smoother motion, slow motion and velocity edits. Choose a compatible CUDA, TensorRT or NCNN/Vulkan backend and your preferred RIFE model. |
| **Export AE Clips** | Exports selected After Effects layers in order, including trimmed clips and precompositions. Choose MP4, MOV or lossless AVI, track progress and cancel safely. |
| **Convert** | Converts media formats, adjusts resolution and frame rate, and supports compatible GPU encoding. |
| **Downloads** | Saves supported videos or images to a folder or brings compatible media into After Effects. Available formats and quality depend on the source. |
| **Topaz** | Connects to a compatible, separately installed Topaz Video AI workflow. Ramen Hub does not include a Topaz license. |
| **Queue & Logs** | Organizes batch jobs, tracks their progress and provides useful error information. |

The extension also supports personalized themes, photo and video backgrounds, and adaptive colors. The desktop app lets you use the core processing tools without opening After Effects.

## Requirements

- Windows 10 or 11 (64-bit).
- Adobe After Effects with CEP extension support if you want to use the panel.
- A modern NVIDIA RTX GPU is recommended for CUDA and TensorRT. NCNN/Vulkan is available for compatible GPUs and models.
- Enough RAM, VRAM and free disk space for your chosen resolution, models and temporary files.
- Internet access for first-time setup, optional components and online updates.

Ramen Hub manages its own Python, VapourSynth and FFmpeg components. No separate Python setup is required. The lightweight installer downloads required components when needed. A fresh installation takes more space than the installer itself.

## Getting started

1. Open [Releases](https://github.com/TT-TheJx/ramen-hub-releases/releases) and download the EXE for the version you want.
2. Verify its SHA-256 checksum before running it.
3. Run the installer and choose the components you need.
4. Open the Ramen Hub desktop app, or open its panel from **Window → Extensions** in a compatible After Effects installation.

Compatible runtimes and models are reused when updating. The installer may request administrator permission to install protected Adobe components. If a native plugin is locked by After Effects, that plugin may need an AE restart.

## Online updates

Only releases approved by the owner are published here. Local development builds are not distributed automatically.

Compatible installed versions show a small notice when a newer stable release is available. Updates are optional. The updater verifies the release manifest's signature and the EXE's SHA-256 checksum before installation. Finish any active renders, conversions or downloads first.

## Verify your download

Each release includes **SHA256SUMS.txt**. In PowerShell, run:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\RamenHub-vVERSION.exe"
```

Replace `VERSION` with the actual version. Compare the result with the published checksum. If they differ, do not run the installer; download it again from this repository.

A SHA-256 checksum verifies file integrity. The signed update manifest provides an additional authenticity check for in-app updates. This is not the same as a Windows Authenticode publisher certificate. Never disable Windows security to install software.

## Uninstall

Use **Settings → Uninstall Ramen Hub** or Windows **Installed apps**. The uninstaller removes the app, AE extension, private runtimes, settings and caches. Your projects and external exports are protected. Removing media stored inside Ramen Hub's own folders is optional.

## Support

Use [Issues](https://github.com/TT-TheJx/ramen-hub-releases/issues) to report a problem. Include your Ramen Hub version, Windows version, After Effects version (if relevant), GPU, selected model/backend and the relevant error message. Remove personal paths and private information from logs before sharing.

This repository contains official downloads and documentation, not the full development workspace. Download only media you have the right to use. Third-party tools and models retain their own licenses.
