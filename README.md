# Animavyr

## Third-party endpoint notice

You are connecting third-party tools that you install and manage yourself. Animavyr does not include or host any model and does not review outputs. Make sure your use complies with applicable laws, model licenses, and Section 6 of the Terms of Service.

Before the first endpoint save, connection test, or model fetch, confirm both the prohibited-use and model/workflow-license statements. The versioned, timestamped receipt is stored locally; clearing app data requires confirmation again.

Animavyr is a local-first creative production workspace for animation creators, storytellers, and AI-assisted visual pipelines.

[Download Animavyr v0.19.0 (Windows x64)](https://github.com/Niaudio/Animavyr/releases/tag/v0.19.0) · [Latest Release](https://github.com/Niaudio/Animavyr/releases/latest) · [繁體中文](README.zh-TW.md)

> This public repository contains product information, documentation, issue tracking, and official release downloads. The Animavyr application source code is not published here and remains proprietary.

**Developed by Animavyr Core Team**<br>
**Releases published by `niaudio-release-bot`**

## Highlights (v0.19.0)

- Organize stories, characters, worlds, audio, motion, keyframes, storyboards, and exports in one local-first workspace, with shared personal and project categories and tags.
- Keep project files and imported media in a user-selected local workspace with original filenames preserved.
- Connect to user-managed LM Studio and ComfyUI services (local or LAN) when AI features are needed, including Animavyr Partner conversations and customizable personalities.
- Choose Text to Video (T2V), Image to Video (I2V), Video to Video (V2V), or Reference to Video (R2V) per Cut in Keyframes, with ComfyUI workflow defaults, project overrides, conditional rule priorities, and a Generation Center for queue monitoring and cancellation.
- Integrate with external creative tools, including Blender via the optional Blender Bridge, Audacity for audio editing and export, external drawing editors, and the optional ComfyUI Node I/O Labeler.
- Receive signed App updates through the built-in updater in **About / License** (the App updater manages Animavyr only; optional companion tools are installed and updated separately).

## Editions and Add-ons

Animavyr is distributed as one Windows x64 application with edition feature gating:

- **Pure Soul**: Free core workspace for organizing stories, assets, and foundational production workflows.
- **Hybrid Soul** and **Sovereign Soul**: Paid one-time editions unlocking expanded AI, ComfyUI workflow, batch generation, and production features.
- **Production Pack**: Optional add-on for audio and motion asset organization, 360° VR panoramas in World View, dialogue version tracking, production progress tracking, and NLE project export.

In **v0.19.0**, the in-app purchase buttons for paid editions and Production Pack show **Coming soon**. Gumroad acts as merchant of record and license key issuer; activating a Gumroad key requires an App version that supports it. See [EULA.md](EULA.md) and [PRIVACY.md](PRIVACY.md) for full terms.

## Download

Current public release: **[Animavyr v0.19.0](https://github.com/Niaudio/Animavyr/releases/tag/v0.19.0)**

- [Latest release page](https://github.com/Niaudio/Animavyr/releases/latest)
- [Direct Windows x64 installer (`Animavyr-Setup-x64.exe`)](https://github.com/Niaudio/Animavyr/releases/latest/download/Animavyr-Setup-x64.exe)
- [Versioned Windows x64 installer (`Animavyr_0.19.0_x64-setup.exe`)](https://github.com/Niaudio/Animavyr/releases/download/v0.19.0/Animavyr_0.19.0_x64-setup.exe)

Animavyr currently distributes an unsigned NSIS installer. Windows may display an unknown-publisher or SmartScreen warning. Verify the attached `.sha256` checksum before installation.

### Optional Companion Tools (v0.19.0 Release)

These tools are optional, distributed as separate downloads on the release page, and are not bundled into the App installer or managed by the App updater:

- **Blender Bridge 0.1.1** (`GPL-3.0-or-later`) — for Animavyr **0.19.0**:
  - Blender 4.2+: [Extension ZIP](https://github.com/Niaudio/Animavyr/releases/download/v0.19.0/Animavyr-Blender-Bridge_0.1.1_blender-4.2plus.zip) (**Get Extensions → Install from Disk**)
  - Blender 4.0 / 4.1: [Legacy Add-on ZIP](https://github.com/Niaudio/Animavyr/releases/download/v0.19.0/Animavyr-Blender-Bridge_0.1.1_legacy-blender-4.0-4.1.zip) (**Add-ons → Install**)
- **ComfyUI Node I/O Labeler 0.1.0** (`MIT License`):
  - [Labeler ZIP](https://github.com/Niaudio/Animavyr/releases/download/v0.19.0/Animavyr-ComfyUI-Node-IO-Labeler_0.1.0.zip) — extract `animavyr_node_io_labeler/` into `ComfyUI/custom_nodes/`

Verify optional component ZIPs against `components.sha256` and `Animavyr_0.19.0_public-manifest.json` on the release page.

## System Requirements

- Windows 10 or Windows 11, 64-bit.
- LM Studio, ComfyUI, Blender, and Audacity are optional, separately installed tools.
- Optional Blender Bridge requires Blender 4.2+ (Extension) or Blender 4.0 / 4.1 (Legacy Add-on). Optional ComfyUI Node I/O Labeler requires a ComfyUI frontend supporting extension commands, keybindings, node menu items, and graph change transactions.
- GPU and VRAM requirements depend on the models and workflows selected by the user.

See [System Requirements](docs/system-requirements.md) and [Installation](docs/installation.md).

## Documentation

- [Getting Started](docs/getting-started.md)
- [Installation](docs/installation.md)
- [System Requirements](docs/system-requirements.md)
- [Privacy and Local AI](docs/privacy-and-local-ai.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Changelog](CHANGELOG.md)
- [Security Reporting](SECURITY.md)

## Issues

Use GitHub Issues for reproducible bugs and feature requests. Do not post license keys, private project files, unreleased builds, credentials, or security vulnerability details in a public issue.

## License and Ownership

Animavyr is proprietary software. See [NOTICE.md](NOTICE.md) and [EULA.md](EULA.md). No open-source license is granted for the application merely because this repository is public. Optional companion tools are distributed under their respective open-source licenses (`GPL-3.0-or-later` for Blender Bridge, `MIT` for ComfyUI Node I/O Labeler) and do not change the proprietary license of the Animavyr App.
