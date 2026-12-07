# Animavyr

## 第三方端點使用提醒

你正在連接自行安裝與管理的第三方工具。Animavyr 不內建或託管任何模型，也不審查輸出內容。請確保你的使用符合適用法律、模型授權與服務條款第 6 條。

首次儲存端點、測試連線或抓取模型時，須確認禁止用途與模型／工作流授權兩項聲明。含版本及時間的確認紀錄只保存在本機；清除 App 資料後需再次確認。

**Developed by Animavyr Core Team**<br>
**Releases published by `niaudio-release-bot`**

Animavyr 是為動畫創作者、故事工作者與 AI 視覺工作流打造的 local-first 創作製作空間。

[下載 Animavyr v0.19.0（Windows x64）](https://github.com/Niaudio/Animavyr/releases/tag/v0.19.0) · [最新版本](https://github.com/Niaudio/Animavyr/releases/latest) · [English](README.md)

> 這個公開 repository 只提供產品資訊、文件、問題回報與官方下載。Animavyr App 原始碼不在此公開，並維持 proprietary software。

## 核心特色（v0.19.0）

- 在同一個 local-first workspace 管理故事、角色、世界觀、音訊、動作、關鍵影格、分鏡與製作輸出，並提供跨專案共用的個人與專案分類及標籤管理。
- 專案檔案與匯入媒體保留在使用者選擇的本機 workspace，並保留原始檔名。
- 需要本機 AI 功能時，可連接由使用者自行管理的 LM Studio 與 ComfyUI（本機或區域網路），並支援可自訂角色個性的 Animavyr Partner 協作對話。
- Keyframes 支援為每個 Cut 個別指定文生影（T2V）、圖片生影（I2V）、影生影（V2V）或參考素材生影（R2V）工作流，搭配 ComfyUI 全域預設、專案覆寫、條件規則優先序與算圖任務中心（Generation Center）檢視進度與取消佇列。
- 支援外部製作工具整合，包括透過選用 Blender Bridge 連動 Blender、Audacity 音訊編輯與匯出、外部繪圖編輯器，以及選用的 ComfyUI Node I/O Labeler。
- 在「關於／授權（About / License）」提供經簽章驗證的內建自動更新器（僅管理 Animavyr App；選用配套工具須分別安裝與更新）。

## 版本與擴充包

Animavyr 以單一 Windows x64 應用程式提供，並依授權解鎖對應功能：

- **Pure Soul**：免費基礎版本，提供核心本機創作空間與基礎製作流程管理。
- **Hybrid Soul** 與 **Sovereign Soul**：一次性買斷付費版本，解鎖進階 AI、ComfyUI 工作流、批次生成與製作功能。
- **Production Pack**：選購擴充包，提供音訊與動態素材整理、世界觀 360° VR 全景、對白版本追蹤、製作進度追蹤與 NLE 剪輯專案匯出。

在 **v0.19.0** 中，付費版本與 Production Pack 的 App 內購買按鈕顯示「即將開賣」。Gumroad 為交易賣方（Merchant of Record）與授權金鑰核發方；啟用 Gumroad 金鑰須使用支援該金鑰的 App 版本。完整條款請參閱[終端使用者授權協議](docs/legal/EULA.zh-TW.md)與[隱私權政策](docs/legal/PRIVACY.zh-TW.md)。

## 下載

目前公開版本：**[Animavyr v0.19.0](https://github.com/Niaudio/Animavyr/releases/tag/v0.19.0)**

- [最新版本頁面](https://github.com/Niaudio/Animavyr/releases/latest)
- [直接下載 Windows x64 安裝檔（`Animavyr-Setup-x64.exe`）](https://github.com/Niaudio/Animavyr/releases/latest/download/Animavyr-Setup-x64.exe)
- [指定版本 Windows x64 安裝檔（`Animavyr_0.19.0_x64-setup.exe`）](https://github.com/Niaudio/Animavyr/releases/download/v0.19.0/Animavyr_0.19.0_x64-setup.exe)

Animavyr 目前提供未簽署的 NSIS 安裝程式，因此 Windows 可能顯示未知發行者或 SmartScreen 警告。安裝前請核對 Release 附帶的 `.sha256` 檔案。

### 選用配套工具（v0.19.0 Release）

以下工具為選用下載，獨立附於 Release 頁面，不包含於 App 安裝程式中，也不由 App 內建更新器管理：

- **Blender Bridge 0.1.1**（`GPL-3.0-or-later`）— 搭配 Animavyr **0.19.0**：
  - Blender 4.2 以上：[Extension ZIP](https://github.com/Niaudio/Animavyr/releases/download/v0.19.0/Animavyr-Blender-Bridge_0.1.1_blender-4.2plus.zip)（**Get Extensions → Install from Disk**）
  - Blender 4.0／4.1：[Legacy Add-on ZIP](https://github.com/Niaudio/Animavyr/releases/download/v0.19.0/Animavyr-Blender-Bridge_0.1.1_legacy-blender-4.0-4.1.zip)（**Add-ons → Install**）
- **ComfyUI Node I/O Labeler 0.1.0**（`MIT License`）：
  - [Labeler ZIP](https://github.com/Niaudio/Animavyr/releases/download/v0.19.0/Animavyr-ComfyUI-Node-IO-Labeler_0.1.0.zip) — 將 `animavyr_node_io_labeler/` 解壓至 `ComfyUI/custom_nodes/`

請使用 Release 附帶的 `components.sha256` 與 `Animavyr_0.19.0_public-manifest.json` 核對選用元件 ZIP。

## 系統需求

- Windows 10 或 Windows 11，64 位元。
- LM Studio、ComfyUI、Blender 與 Audacity 為選用且需另外安裝的第三方工具。
- 選用的 Blender Bridge 需 Blender 4.2 以上（Extension）或 Blender 4.0／4.1（Legacy Add-on）。選用的 ComfyUI Node I/O Labeler 需支援擴充命令、快捷鍵、節點選單與 graph change transaction 的 ComfyUI 前端。
- GPU 與 VRAM 需求取決於使用者選擇的模型與工作流。

請參閱[系統需求](docs/system-requirements.zh-TW.md)與[安裝說明](docs/installation.zh-TW.md)。

## 文件

- [快速開始](docs/getting-started.zh-TW.md)
- [安裝說明](docs/installation.zh-TW.md)
- [系統需求](docs/system-requirements.zh-TW.md)
- [隱私與本機 AI](docs/privacy-and-local-ai.zh-TW.md)
- [疑難排解](docs/troubleshooting.zh-TW.md)
- [更新紀錄索引](CHANGELOG.md)
- [安全性回報](SECURITY.zh-TW.md)

## 問題回報

一般 Bug 與功能建議可使用 GitHub Issues。請勿在公開 Issue 張貼 License Key、私人專案內容、未公開 build、憑證、token 或漏洞細節。

## 授權與權利

Animavyr 是專有軟體。請參閱[專有軟體聲明](NOTICE.zh-TW.md)與[終端使用者授權協議](docs/legal/EULA.zh-TW.md)。Public repository 不代表 App 採用開源授權。隨 Release 附帶的選用配套工具依各自開源授權提供（Blender Bridge 為 `GPL-3.0-or-later`，ComfyUI Node I/O Labeler 為 `MIT`），不改變 Animavyr App 本身的專有授權。
