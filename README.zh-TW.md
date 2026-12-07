# Animavyr

## 第三方端點使用提醒

你正在連接自行安裝與管理的第三方工具。Animavyr 不內建或託管任何模型，也不審查輸出內容。請確保你的使用符合適用法律、模型授權與服務條款第 6 條。

首次儲存端點、測試連線或抓取模型時，須確認禁止用途與模型／工作流授權兩項聲明。含版本及時間的確認紀錄只保存在本機；清除 App 資料後需再次確認。

**Developed by Animavyr Core Team**<br>
**Releases published by `niaudio-release-bot`**

Animavyr 是為動畫創作者、故事工作者與 AI 視覺工作流打造的 local-first 創作製作空間。

[下載最新版 Windows App](https://github.com/Niaudio/Animavyr/releases/latest) · [版本更新說明](https://github.com/Niaudio/Animavyr/releases) · [English](README.md)

> 這個公開 repository 只提供產品資訊、文件、問題回報與官方下載。Animavyr App 原始碼不在此公開，並維持 proprietary software。

## 整體功能介紹

Animavyr 將動畫前製與 AI 輔助視覺工作流整合在單一 local-first 桌面工作空間中。所有專案資料、媒體素材與工作流都保存在使用者選定的本機資料夾內，保留原始檔名，並讓使用者完全掌握備份與自行部署的本機 AI 服務。

### 核心製作模組

- **故事與對白（Story & Dialogue）**：撰寫與管理章節及故事片段（Fragments）、預覽概念草圖、整理並連結各集對白至對應鏡頭；可透過自行連接的 LM Studio 進行故事分析，並與支援內建或自訂角色個性的 **Animavyr Partner** 協作討論。
- **角色與世界觀（Characters & World）**：管理角色與場景素材庫、透過 3D 鏡頭角度控制器維持視覺連貫性、於世界觀檢視 360° VR 全景，並以跨專案共用的個人與專案分類及標籤系統（Taxonomy）整理素材。
- **音訊與動態（Audio & Motions）**：管理專案音訊與動態參考素材庫、收藏與篩選動態素材、將音訊與動態參考一次指派給多個 Cut，並透過 Audacity 整合建立與自動化匯出 `.aup3` 音訊工程。
- **關鍵影格與 ComfyUI 工作流（Keyframes & ComfyUI Workflows）**：分開管理鏡頭描述與 ComfyUI 提示詞、為每個 Cut 個別選擇文生影（T2V）／圖片生影（I2V）／影生影（V2V）／參考素材生影（R2V）模式與對應工作流，並支援全域預設、專案覆寫與條件規則優先序。App 管理的 ComfyUI 工作流 JSON 更新提供相容性預覽與單一版本還原。
- **算圖任務中心（Generation Center）**：即時檢視排隊中與執行中的 ComfyUI 任務提示詞預覽、耗時與結果，可從已完成任務跳回來源項目、取消佇列請求，並在批次完成後優先排程同一工作流與端點的等待批次。
- **分鏡與製作輸出（Storyboard & Production）**：同步編輯分鏡動作與對白、多選管理影片與獨立追蹤各版本 HD 升頻、檢查全專案製作健康度，以及匯出 NLE 剪輯專案。
- **外部創作工具整合（External Creative Tools）**：支援與外部繪圖編輯器、Audacity 音訊編輯往返整合，並可選配 **Blender Bridge**（支援分集共享 Blender 工作區與時間軸同步的動態參考預覽）及 **ComfyUI Node I/O Labeler**（於節點標題加上 Input／Output 標記）。
- **內建 App 更新器**：於**關於／授權（About / License）**自動檢查經簽章驗證的 Animavyr App 更新，並只在使用者確認後下載與安裝。選用配套工具須分別安裝與更新。

## 版本與擴充包

Animavyr 以單一 Windows x64 應用程式提供，並依授權解鎖對應功能：

- **Pure Soul**：免費基礎版本，提供核心本機故事、素材與基礎製作流程管理。
- **Hybrid Soul** 與 **Sovereign Soul**：一次性買斷付費版本，解鎖進階 AI 協作、ComfyUI 工作流自動化、批次生成與進階製作功能。
- **Production Pack**：選購擴充包，提供音訊與動態素材整理、世界觀 360° VR 全景、對白版本追蹤、製作進度追蹤與 NLE 剪輯專案匯出。

付費授權為一次性、非訂閱制；Gumroad 為交易賣方（Merchant of Record）與授權金鑰核發方（啟用 Gumroad 金鑰須使用支援該金鑰的 App 版本）。完整條款請參閱[終端使用者授權協議](docs/legal/EULA.zh-TW.md)與[隱私權政策](docs/legal/PRIVACY.zh-TW.md)。

## 下載

- [最新版本頁面（含版本更新說明、驗證雜湊與配套工具）](https://github.com/Niaudio/Animavyr/releases/latest)
- [直接下載 Windows x64 安裝檔（`Animavyr-Setup-x64.exe`）](https://github.com/Niaudio/Animavyr/releases/latest/download/Animavyr-Setup-x64.exe)

Animavyr 目前提供未簽署的 NSIS 安裝程式，因此 Windows 可能顯示未知發行者或 SmartScreen 警告。安裝前請核對 Release 附帶的 `.sha256` 檔案。

### 選用配套工具

以下選用套件獨立附於各次 [GitHub Release](https://github.com/Niaudio/Animavyr/releases/latest) 頁面，不包含於 App 安裝程式中，也不由 App 內建更新器管理：

- **Blender Bridge**（`GPL-3.0-or-later`）— 提供 Blender 4.2 以上使用的 Extension ZIP，以及 Blender 4.0／4.1 使用的 Legacy Add-on ZIP。
- **ComfyUI Node I/O Labeler**（`MIT License`）— 在 ComfyUI 節點標題加上 Input 與 Output 標記的前端擴充套件。

安裝與檔案雜湊驗證步驟請參閱[安裝說明](docs/installation.zh-TW.md)。

## 系統需求

- Windows 10 或 Windows 11，64 位元。
- LM Studio、ComfyUI、Blender 與 Audacity 為選用且需另外安裝的第三方工具。
- GPU、RAM 與 VRAM 需求取決於使用者選擇的模型與工作流。

請參閱[系統需求](docs/system-requirements.zh-TW.md)與[安裝說明](docs/installation.zh-TW.md)。

## 文件

- [快速開始](docs/getting-started.zh-TW.md)
- [安裝說明](docs/installation.zh-TW.md)
- [系統需求](docs/system-requirements.zh-TW.md)
- [隱私與本機 AI](docs/privacy-and-local-ai.zh-TW.md)
- [疑難排解](docs/troubleshooting.zh-TW.md)
- [版本發布與更新紀錄](https://github.com/Niaudio/Animavyr/releases)
- [安全性回報](SECURITY.zh-TW.md)

## 問題回報

一般 Bug 與功能建議可使用 GitHub Issues。請勿在公開 Issue 張貼 License Key、私人專案內容、未公開 build、憑證、token 或漏洞細節。

## 授權與權利

Animavyr 是專有軟體。請參閱[專有軟體聲明](NOTICE.zh-TW.md)與[終端使用者授權協議](docs/legal/EULA.zh-TW.md)。Public repository 不代表 App 採用開源授權。隨 Release 附帶的選用配套工具依各自開源授權提供（Blender Bridge 為 `GPL-3.0-or-later`，ComfyUI Node I/O Labeler 為 `MIT`），不改變 Animavyr App 本身的專有授權。
