# Installing Animavyr on Windows

## Animavyr App

1. Open the [latest release page](https://github.com/Niaudio/Animavyr/releases/latest) (currently **[v0.19.0](https://github.com/Niaudio/Animavyr/releases/tag/v0.19.0)**).
2. Download `Animavyr-Setup-x64.exe` or the versioned Windows x64 installer (`Animavyr_0.19.0_x64-setup.exe`).
3. Download the matching `.sha256` file and compare the installer checksum before running it.
4. Run the installer and follow the Windows prompts.
5. Launch Animavyr from the Start menu or desktop shortcut.

Once installed, **About / License** checks for signed App updates automatically and downloads or installs an update only after your confirmation. The built-in updater manages the Animavyr App only; it does not install, overwrite, or update optional companion tools.

## Unknown Publisher and SmartScreen

The current default installer is unsigned (no Windows Authenticode signature). Windows may therefore show an unknown-publisher or SmartScreen warning. Confirm that the download came from this repository's official Release page and that its SHA-256 matches the attached checksum before choosing to continue.

An unsigned installer is not evidence of tampering by itself, but it does not provide Authenticode publisher identity. Stop if the checksum differs or the download came from another location.

## Optional Companion Tools (v0.19.0 Release)

These companion tools are optional, distributed separately on the release page, and verified with `components.sha256` and `Animavyr_0.19.0_public-manifest.json`.

### Blender Bridge 0.1.1 (Optional, `GPL-3.0-or-later`)

Install and enable **only one** ZIP matching your Blender version, then restart Blender:

- **Blender 4.2 and later**: Download `Animavyr-Blender-Bridge_0.1.1_blender-4.2plus.zip`, open Blender **Edit → Preferences → Get Extensions → Install from Disk**, and enable Animavyr Bridge.
- **Blender 4.0 or 4.1**: Download `Animavyr-Blender-Bridge_0.1.1_legacy-blender-4.0-4.1.zip`, open Blender **Edit → Preferences → Add-ons → Install**, and enable Animavyr Bridge.

If Bridge 0.1.1 was installed from an earlier release, reinstall it from the v0.19.0 release ZIP to receive the updated export naming behavior.

### ComfyUI Node I/O Labeler 0.1.0 (Optional, `MIT License`)

1. Download `Animavyr-ComfyUI-Node-IO-Labeler_0.1.0.zip`.
2. Extract the single `animavyr_node_io_labeler/` folder into `ComfyUI/custom_nodes/`.
3. Restart ComfyUI and refresh your browser.

If an older `comfyui-node-io-labeler/` folder exists in `custom_nodes/`, move it out first to avoid duplicate loading.

## Third-Party Services and External Editors

LM Studio, ComfyUI, Blender, and Audacity are optional and are not bundled with Animavyr. Install and run them separately only if you want to use the corresponding local AI or external production workflows.
