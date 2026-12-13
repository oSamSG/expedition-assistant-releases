# 遠征助手 3.28.0 · Edge

[下載手動版 ZIP](https://github.com/oSamSG/expedition-assistant-releases/raw/refs/heads/main/Expedition-3.28.0.zip) · [核對 SHA256](SHA256SUMS) · [簽署版 CRX](Expedition-3.28.0.crx)

**[下載四頁圖解說明書](Expedition-3.28.0-Guide.pdf)** · [技能庫資料](skills.json)

## 3.28 新增技能管理

停止腳本後展開「技能管理」。先複製預設六招，依職業命名，拖曳列或用 ↑ 排序。啟用 1–6 招學習技能，可選持續升級、學一次、指定等級，另可直接放逐。自訂配置由助手逐張選擇。執行前請關閉遊戲內自動選技。

配置自動存於本機，切換職業時請手動選取對應配置。可用匯入、匯出轉移單組配置。匯出會包含配置名稱，請勿在名稱內填入個人資料。技能庫會在開啟助手且距上次成功同步滿一天時，從 GitHub 檢查新名稱，也可以按「更新技能庫」立即更新。GitHub 會收到正常下載請求，助手不會送出個人配置。同步名稱不會更新程式。


## 初次使用

解壓 ZIP，在 Edge 開啟 edge://extensions，啟用開發人員模式，載入解壓縮的擴充功能，選擇含 manifest.json 的資料夾。先停用舊版避免重複操作。在 RO HANS 遊戲頁按 Alt+Shift+K 或點擴充功能圖示。手動版更新時覆蓋原資料夾再按重新載入。

展開「版本與相容性」，在本機設定角色和伺服器。使用新資料夾或切換安裝方式後請重新確認設定。開啟遊戲的章節選單，按「同步目前章節」可補入已知章節內新出現的地圖及支援的周目。新章節或介面改版可能需要新版助手。

## 管理員自架更新

適用符合 [Edge 自架條件](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-manage-extensions-webstore) 的受管理電腦。將 [範例](ExtensionSettings.example.json) 內單一 ID 的設定合併至現有 ExtensionSettings 政策，保留其他項目。先於測試機確認 edge://policy 政策生效、安裝版本及下一版升級。更新來源必須可匿名取得 XML 及 CRX，請確認網路代理、快取及回應類型。開發人員模式載入的資料夾不會套用這個更新機制。

- 固定 ID 為 mbmjjnkbfoidgjeamfcpigpkepcagjfa
- [更新資訊](https://raw.githubusercontent.com/oSamSG/expedition-assistant-releases/main/update.xml)

## 使用注意

公開安裝包可解開查看程式。角色與伺服器未預填，設定儲存在本機。助手僅對指定遊戲頁啟動，透過 activeTab、scripting 和 storage 操作頁面及保存偏好。閃避可能讀取作用中分頁的畫面，在本機分析。背景節流、分頁凍結、畫面遮擋及地形都可能影響執行。

請先確認遊戲規則。副本會消耗點數。自動販賣可能賣掉背包內原有的普通至傳說裝備，售出無法復原。請確認範圍後再啟用。按停止腳本只會停止助手，遊戲仍會進行。
