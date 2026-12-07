# Animavyr

## Third-party endpoint notice

You are connecting third-party tools that you install and manage yourself. Animavyr does not include or host any model and does not review outputs. Make sure your use complies with applicable laws, model licenses, and Section 6 of the Terms of Service.

Before the first endpoint save, connection test, or model fetch, confirm both the prohibited-use and model/workflow-license statements. The versioned, timestamped receipt is stored locally; clearing app data requires confirmation again.

Animavyr is a local-first creative production workspace for animation creators, storytellers, and AI-assisted visual pipelines.

[Download the latest Windows release](https://github.com/Niaudio/Animavyr/releases/latest) · [Release Notes](https://github.com/Niaudio/Animavyr/releases) · [繁體中文](README.zh-TW.md)

> This public repository contains product information, documentation, issue tracking, and official release downloads. The Animavyr application source code is not published here and remains proprietary.

**Developed by Animavyr Core Team**<br>
**Releases published by `niaudio-release-bot`**

## What Animavyr Does

Animavyr brings the full animation pre-production and AI-assisted visual pipeline into a single local-first desktop workspace. All project data, media assets, and workflows stay in the local workspace folder you choose—preserving original filenames and giving you full control over backups and local AI services.

### Core Production Modules

- **Story & Dialogue**: Write and organize chapters and story fragments, preview concept sketches, record and link episode dialogue to shots, and collaborate with **Animavyr Partner** (with built-in or customizable character personalities) and AI story analysis via your own LM Studio endpoint.
- **Characters & World**: Manage character and scene asset libraries, control 3D camera angles for visual continuity, explore 360° VR panoramas in World View, and organize assets across projects with shared personal and project categories and tags.
- **Audio & Motions**: Organize project audio and motion reference libraries, favorite and filter motion assets, batch-assign audio and motion references to multiple Cuts, and create or export `.aup3` audio projects through Audacity integration.
- **Keyframes & ComfyUI Workflows**: Edit shot descriptions and ComfyUI prompts in separate tabs, choose Text to Video (T2V), Image to Video (I2V), Video to Video (V2V), or Reference to Video (R2V) per Cut, and configure global defaults, project overrides, and prioritized conditional workflow rules. Update App-managed ComfyUI workflow JSONs with compatibility previews and single-version restore.
- **Generation Center**: Monitor queued and running ComfyUI tasks with prompt previews, elapsed time, and results; jump back to source items, cancel requests, and let finished batches prioritize waiting tasks that share the same workflow and endpoint.
- **Storyboard & Production**: Edit action and dialogue side by side, manage multiple Cut videos and independent HD upscale tracking per version, inspect project-wide production health, and export NLE project files.
- **External Creative Tools**: Connect with external drawing editors, Audacity for audio editing, Blender via the optional **Blender Bridge** (including shared episode workspaces and timeline-synced motion reference previews), and ComfyUI via the optional **ComfyUI Node I/O Labeler**.
- **Built-in App Updater**: Check for and install signed Animavyr App updates in **About / License** after your confirmation. Optional companion tools are installed and updated separately.

## Editions and Add-ons

Animavyr is distributed as one Windows x64 application with edition feature gating:

- **Pure Soul**: Free core workspace for local story, asset, and foundational production management.
- **Hybrid Soul** and **Sovereign Soul**: Paid one-time editions unlocking expanded AI assistance, ComfyUI workflow automation, batch generation, and advanced production features.
- **Production Pack**: Optional add-on providing audio and motion asset organization, 360° VR panoramas in World View, dialogue version tracking, production progress tracking, and NLE project export.

Paid licenses are one-time, non-subscription licenses; Gumroad acts as merchant of record and license key issuer (activating a Gumroad key requires an App version that supports it). See [EULA.md](EULA.md) and [PRIVACY.md](PRIVACY.md) for governing terms.

## Download

- [Latest release page (version notes, checksums, and companion tools)](https://github.com/Niaudio/Animavyr/releases/latest)
- [Direct Windows x64 installer (`Animavyr-Setup-x64.exe`)](https://github.com/Niaudio/Animavyr/releases/latest/download/Animavyr-Setup-x64.exe)

Animavyr currently distributes an unsigned NSIS installer. Windows may display an unknown-publisher or SmartScreen warning. Verify the attached `.sha256` checksum before installation.

### Optional Companion Tools

Optional companion packages are attached separately to each [GitHub Release](https://github.com/Niaudio/Animavyr/releases/latest) (not bundled into the App installer or managed by the App updater):

- **Blender Bridge** (`GPL-3.0-or-later`) — Extension ZIP for Blender 4.2+ and Legacy Add-on ZIP for Blender 4.0 / 4.1.
- **ComfyUI Node I/O Labeler** (`MIT License`) — Custom node frontend extension for marking Input and Output node titles in ComfyUI.

See [Installation](docs/installation.md) for setup and checksum verification steps.

## System Requirements

- Windows 10 or Windows 11, 64-bit.
- LM Studio, ComfyUI, Blender, and Audacity are optional, separately installed tools.
- GPU, RAM, and VRAM requirements depend on the models and workflows selected by the user.

See [System Requirements](docs/system-requirements.md) and [Installation](docs/installation.md).

## Documentation

- [Getting Started](docs/getting-started.md)
- [Installation](docs/installation.md)
- [System Requirements](docs/system-requirements.md)
- [Privacy and Local AI](docs/privacy-and-local-ai.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Releases & Version Notes](https://github.com/Niaudio/Animavyr/releases)
- [Security Reporting](SECURITY.md)

## Issues

Use GitHub Issues for reproducible bugs and feature requests. Do not post license keys, private project files, unreleased builds, credentials, or security vulnerability details in a public issue.

## License and Ownership

Animavyr is proprietary software. See [NOTICE.md](NOTICE.md) and [EULA.md](EULA.md). No open-source license is granted for the application merely because this repository is public. Optional companion tools are distributed under their respective open-source licenses (`GPL-3.0-or-later` for Blender Bridge, `MIT` for ComfyUI Node I/O Labeler) and do not change the proprietary license of the Animavyr App.
