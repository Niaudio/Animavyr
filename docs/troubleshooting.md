# Troubleshooting

## The installer checksum does not match

Do not run the installer. Delete it and download it again from the official GitHub Release page. If the mismatch persists, open a Bug Report without attaching the installer itself.

## Windows shows an unknown publisher warning

The current default installer is unsigned. Verify the source URL and SHA-256 before deciding whether to continue. See [Installation](installation.md).

## LM Studio or ComfyUI cannot connect

- Confirm the service is running.
- Confirm the endpoint configured in Animavyr matches the service address and port (local or LAN).
- Complete both third-party endpoint confirmation checkboxes on first endpoint save, connection test, or model fetch.
- Check the service's own logs and firewall settings.
- If ComfyUI is unavailable, restore the service connection before parsing workflow nodes and parameters.
- Review whether an imported workflow or custom node expects an external endpoint.

## External creative tools (Blender Bridge, ComfyUI Labeler, Audacity)

- **Blender Bridge**: Install only one ZIP matching your Blender version (Extension ZIP for Blender 4.2+, Legacy Add-on ZIP for Blender 4.0 / 4.1), enable it in Preferences, and restart Blender.
- **ComfyUI Node I/O Labeler**: Confirm `animavyr_node_io_labeler/` is extracted directly inside `ComfyUI/custom_nodes/`, remove any older `comfyui-node-io-labeler/` folder, restart ComfyUI, and refresh your browser. Verify your ComfyUI frontend supports extension commands, keybindings, node menu items, and graph change transactions.
- **Audacity**: Use the Audacity connection test and setup guidance in **Advanced Settings** to confirm automation is enabled before creating or exporting `.aup3` projects from within Animavyr.
- Remember that the Animavyr App's built-in updater updates only the App; update optional companion tools separately from the GitHub Release page.

## A project or media file is unavailable

Confirm that the selected workspace, drive, network share, and referenced files are still available. Restore from backup if files were moved or removed outside Animavyr.
