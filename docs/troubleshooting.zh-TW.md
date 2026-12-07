# 疑難排解

## 安裝檔 checksum 不符

請勿執行安裝檔。刪除該檔案，再從官方 GitHub Release 頁面重新下載。若仍不符，請建立 Bug Report，且不要附上安裝檔本身。

## Windows 顯示未知發行者警告

目前預設安裝檔未簽章。請先核對下載來源與 SHA-256，再決定是否繼續。詳見[安裝說明](installation.zh-TW.md)。

## LM Studio 或 ComfyUI 無法連線

- 確認服務正在執行。
- 確認 Animavyr 設定的服務位址與連接埠相符（本機或區域網路）。
- 首次儲存端點、測試連線或抓取模型時，請先勾選兩項第三方端點確認聲明。
- 檢查服務本身的 logs 與防火牆設定。
- 若 ComfyUI 無法連線，請先恢復服務連線，再解析工作流節點與參數。
- 檢查匯入的工作流或自訂節點是否需要外部服務位址。

## 外部創作工具（Blender Bridge、ComfyUI Labeler、Audacity）

- **Blender Bridge**：請確認只安裝符合 Blender 版本的單一 ZIP（Blender 4.2 以上用 Extension ZIP；4.0／4.1 用 Legacy Add-on ZIP），於偏好設定啟用後重新啟動 Blender。
- **ComfyUI Node I/O Labeler**：確認 `animavyr_node_io_labeler/` 已直接解壓至 `ComfyUI/custom_nodes/`，若存在舊的 `comfyui-node-io-labeler/` 請先移出，接著重啟 ComfyUI 並重新整理瀏覽器；同時確認 ComfyUI 前端支援擴充命令、快捷鍵、節點選單與 graph change transaction。
- **Audacity**：從 Animavyr 建立或匯出 `.aup3` 工程前，請先在**進階設定**執行 Audacity 連線測試並依操作說明確認已啟用自動化功能。
- 請注意，Animavyr App 內建更新器只更新 App 本身，選用配套工具須從 GitHub Release 頁面另行下載更新。

## 專案或媒體檔案無法使用

確認選定的 workspace、磁碟、網路共用位置與引用檔案仍可存取。若檔案在 Animavyr 外被移動或刪除，請從備份還原。
