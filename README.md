# CourtIQ Official Update Center

此公開儲存庫專供 CourtIQ Friends（Windows x64）更新分發，不是原始碼儲存庫。

**狀態：準備中。尚未配置正式發布公鑰，也尚未發布經原生 Windows 驗收及簽署的版本。請勿將此頁視為可安裝版本。**

## 更新規格（v1）

- 儲存庫：`bzhou0731/-CourtIQ-Updates`
- 更新通道：`friends`；平台：`windows-x64`
- 正式版本標籤：`vX.Y.Z`（例如 `v8.1.2`，純數字版本，必須高於目前客戶端）
- 每個正式 GitHub Release 必須上傳這兩個檔案：
  - `CourtIQ-Friends-Windows-x64.exe`：已驗收的 Windows x64 主程式
  - `courtiq-friends-windows-x64.json`：簽章封套（JSON 中的 `manifest` 與 `signature` 為 Base64；簽章涵蓋原始 manifest 位元組及固定領域分隔前綴）
- 客戶端從 `/releases/latest/download/courtiq-friends-windows-x64.json` 讀取；驗證內嵌 Ed25519 公鑰以及 manifest 的儲存庫、平台、通道及版本。
- 經簽署的 manifest 包含 `schema`、`repository`、`channel`、`platform`、`version`、`size` 和 `sha256`。
- 下載路徑由已驗證的版本與固定資產名稱產生。必須核對精確大小、SHA-256、Windows x64 PE 格式，並在切換前再次驗證。未嵌入可信公鑰的候選版禁止線上更新。

## 發布安全

管理者先在自己的 Windows 帳戶建立並保管金鑰；**永遠不要上傳私鑰、Token、密碼、朋友的個人資料或自用版素材。** 首次以可信管道交付嵌有公鑰的客戶端。後續完成測試、簽署及驗證後才發布正式 Release。可先以 Draft 儲存並檢查兩個資產，完成才公開。另附適用的第三方授權通知。

更新採新舊執行檔並存、關閉舊程式後建立本機資料備份的設計，不覆寫原始執行檔。若新版無法開啟，使用原始版本與已核對的備份。這並非 Windows Authenticode 程式碼簽章。

目前只有更新中心規格，不代表任何執行檔已發布。
