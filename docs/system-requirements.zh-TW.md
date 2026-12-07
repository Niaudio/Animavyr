# 系統需求

| 項目 | 最低需求 | 本機 AI／外部工具建議配置 |
| --- | --- | --- |
| 作業系統 | Windows 10／11，64 位元 | Windows 11，64 位元 |
| 儲存空間 | 足以容納 App 與專案檔案 | 額外 SSD 空間供模型與生成媒體使用 |
| GPU | 非生成工作流程可使用內建顯示晶片 | 依所選模型配置適當 VRAM 的 NVIDIA GPU |
| 本機 AI（選用） | 非必要 | 另外安裝 LM Studio 與／或 ComfyUI（本機或區域網路） |
| Blender Bridge（選用） | 非必要 | Blender 4.2 以上（Extension ZIP）或 Blender 4.0／4.1（Legacy Add-on ZIP） |
| ComfyUI Node I/O Labeler（選用） | 非必要 | 支援擴充命令、快捷鍵、節點選單與 graph change transaction 的 ComfyUI 前端 |
| Audacity 與外部編輯器（選用） | 非必要 | 另外安裝 Audacity 與／或外部繪圖編輯器 |

實際 CPU、RAM、VRAM 與儲存空間需求，主要取決於使用者選擇的模型、自訂節點與工作流。各版本的配套元件版本與說明請參閱 [GitHub Releases](https://github.com/Niaudio/Animavyr/releases)。請注意，`4.2+` 代表 Blender Extension 格式的最低支援版本，不代表已實測所有未來的 Blender 版本。
