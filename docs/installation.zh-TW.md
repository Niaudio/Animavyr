# 在 Windows 安裝 Animavyr

## Animavyr App

1. 開啟[最新版本頁面](https://github.com/Niaudio/Animavyr/releases/latest)（目前為 **[v0.19.0](https://github.com/Niaudio/Animavyr/releases/tag/v0.19.0)**）。
2. 下載 `Animavyr-Setup-x64.exe` 或帶有版本號的 Windows x64 安裝檔（`Animavyr_0.19.0_x64-setup.exe`）。
3. 下載對應的 `.sha256` 檔案，在執行前核對安裝檔的 checksum。
4. 執行安裝檔，依 Windows 畫面提示完成安裝。
5. 從開始功能表或桌面捷徑啟動 Animavyr。

安裝完成後，可在**關於／授權（About / License）**自動檢查經簽章驗證的 App 更新，並只在使用者確認後下載與安裝。內建更新器僅管理 Animavyr App，不會安裝、覆蓋或更新選用配套工具。

## 未知發行者與 SmartScreen

目前預設安裝檔未簽署（尚無 Windows Authenticode 簽章），因此 Windows 可能顯示未知發行者或 SmartScreen 警告。在決定繼續之前，請確認檔案來自本 repository 的官方 Release 頁面，且 SHA-256 與附帶的 checksum 一致。

未簽章本身不代表檔案遭到竄改，但也無法提供 Authenticode 發行者身分驗證。若 checksum 不符，或檔案來自其他來源，請停止安裝。

## 選用配套工具（v0.19.0 Release）

以下配套工具為選用下載，獨立附於 Release 頁面，並可使用 `components.sha256` 與 `Animavyr_0.19.0_public-manifest.json` 核對雜湊值與版本資訊。

### Blender Bridge 0.1.1（選用，`GPL-3.0-or-later`）

請依 Blender 版本擇一安裝並啟用其中一份 ZIP，完成後重新啟動 Blender：

- **Blender 4.2 以上**：下載 `Animavyr-Blender-Bridge_0.1.1_blender-4.2plus.zip`，於 Blender 開啟 **Edit → Preferences → Get Extensions → Install from Disk** 安裝並啟用 Animavyr Bridge。
- **Blender 4.0 或 4.1**：下載 `Animavyr-Blender-Bridge_0.1.1_legacy-blender-4.0-4.1.zip`，於 Blender 開啟 **Edit → Preferences → Add-ons → Install** 安裝並啟用 Animavyr Bridge。

若先前已安裝過舊版 Release 的 Bridge 0.1.1，請以 v0.19.0 附帶的 ZIP 重新安裝以取得更新的匯出命名行為。

### ComfyUI Node I/O Labeler 0.1.0（選用，`MIT License`）

1. 下載 `Animavyr-ComfyUI-Node-IO-Labeler_0.1.0.zip`。
2. 將單一 `animavyr_node_io_labeler/` 資料夾解壓縮至 `ComfyUI/custom_nodes/`。
3. 重新啟動 ComfyUI 並重新整理瀏覽器。

若 `custom_nodes/` 中已有舊的 `comfyui-node-io-labeler/` 資料夾，請先移出以避免重複載入。

## 第三方服務與外部編輯器

LM Studio、ComfyUI、Blender 與 Audacity 為選用工具，不隨 Animavyr 提供。只有需要對應的本機 AI 或外部製作工作流程時，才需另外安裝並啟動這些服務。
