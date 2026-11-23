# PUSHHAND Studio 網頁

PUSHHAND 舞蹈教室的課程預約頁與櫃台報到頁，放在 GitHub Pages。

| 頁面 | 網址 | 給誰用 |
|---|---|---|
| 課程預約 | https://jyunhung.github.io/pushhand/ | 學員、家長 |
| 櫃台報到 | https://jyunhung.github.io/pushhand/checkin.html | 櫃台（要輸入報到頁 PIN） |

## 架構
- 這個 repo 只有網頁（HTML），不放任何會員資料。
- 資料都在 Google 試算表「PUSHHAND_會員系統_v2」，網頁透過 Google Apps Script 專案「PUSHHAND 預約系統」的 API 讀寫（`index.html`、`checkin.html` 裡的 `API_URL`）。
- 每晚開班名單、課卡提醒、今日報告這些排程和寄信，都還是在 Apps Script 執行。

## 改網頁
直接在 GitHub 上編輯 `index.html` 或 `checkin.html` 並 Commit，大約 1 分鐘後網站就會更新。

## 改後端（Apps Script）
改完要到 Apps Script「部署 → 管理部署作業 → 編輯 → 版本：建立新版本 → 部署」，不要按「新增部署作業」，不然 API 網址會變。
要用 ken.hung@contin.com.tw 帳號操作。

## 報到頁預覽
網址加上 `?demo=1` 會用範例資料，不連後端：https://jyunhung.github.io/pushhand/checkin.html?demo=1
