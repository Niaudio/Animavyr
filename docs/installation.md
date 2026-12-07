# Installing Animavyr on Windows

## Animavyr App

1. Open the [latest release page](https://github.com/Niaudio/Animavyr/releases/latest).
2. Download `Animavyr-Setup-x64.exe` or the versioned Windows x64 installer (`Animavyr_<version>_x64-setup.exe`).
3. Download the matching `.sha256` file and compare the installer checksum before running it.
4. Run the installer and follow the Windows prompts.
5. Launch Animavyr from the Start menu or desktop shortcut.

Once installed, **About / License** checks for signed App updates automatically and downloads or installs an update only after your confirmation. The built-in updater manages the Animavyr App only; it does not install, overwrite, or update optional companion tools.

## Unknown Publisher and SmartScreen

The current default installer is unsigned (no Windows Authenticode signature). Windows may therefore show an unknown-publisher or SmartScreen warning. Confirm that the download came from this repository's official Release page and that its SHA-256 matches the attached checksum before choosing to continue.

An unsigned installer is not evidence of tampering by itself, but it does not provide Authenticode publisher identity. Stop if the checksum differs or the download came from another location.

## Optional Companion Tools

Optional companion packages are attached separately to each release on the [Releases](https://github.com/Niaudio/Animavyr/releases/latest) page. Verify downloaded ZIPs against `components.sha256` and the release's public manifest JSON.

### Blender Bridge (Optional, `GPL-3.0-or-later`)

Install and enable **only one** ZIP matching your Blender version, then restart Blender:

- **Blender 4.2 and later**: Download the `blender-4.2plus` Extension ZIP, open Blender **Edit → Preferences → Get Extensions → Install from Disk**, and enable Animavyr Bridge.
- **Blender 4.0 or 4.1**: Download the `legacy-blender-4.0-4.1` Legacy Add-on ZIP, open Blender **Edit → Preferences → Add-ons → Install**, and enable Animavyr Bridge.

When a release includes an updated Bridge package, reinstall it from that release's ZIP and restart Blender.

### ComfyUI Node I/O Labeler (Optional, `MIT License`)

1. Download the `Animavyr-ComfyUI-Node-IO-Labeler` ZIP from the release page.
2. Extract the single `animavyr_node_io_labeler/` folder into `ComfyUI/custom_nodes/`.
3. Restart ComfyUI and refresh your browser.

If an older `comfyui-node-io-labeler/` folder exists in `custom_nodes/`, move it out first to avoid duplicate loading.

## Third-Party Services and External Editors

LM Studio, ComfyUI, Blender, Audacity, and external drawing editors are optional and are not bundled with Animavyr. Install and run them separately only if you want to use the corresponding local AI or external production workflows.
