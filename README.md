# Daily English

財經科技英文學習日誌｜每日打卡與複習總結，中學英文程度友善。
來源：BBC News Podcast · Bloomberg Television · Bloomberg Tech · Real Vision。

網站：https://lemonclff.github.io/daily-english/

## 檔案結構

- `index.html` — 學習日誌網頁（可離線開啟）。每日打卡、複習總結、學習卡、詞彙庫、排程與備份；打卡紀錄存在瀏覽器本機。
- `data/vocab.json` — 學習單字庫（canonical，機器可讀）。每字有英文、詞性、讀音、中文解釋、例句、來源頻道及來源紀錄。
- `data/learning_logs.json` — 每日複習總結紀錄（canonical）。每篇有日期、頻道、主題、重點總結、詞彙、金句及影片連結。
- `data/routine_tasks.json` — 每日例行任務。

截至 2026-12-11：13 篇複習總結（2026-11-29 至 2026-12-10），96 個不重複學習單字。

## 學習排程（香港時間）

- 平日精選：星期一至五約 08:00，15–30 分鐘精聽
- 週末精選：星期六及日約 11:00，15–30 分鐘精聽
- 每日晚間重溫：每日約 21:00，15 分鐘（詞彙回顧 + 小測驗 + 句型拆解跟讀）
- 每週總複習：星期日約 17:00，15 分鐘

## 單字如何推送到這個 repo

`data/vocab.json` 及 `data/learning_logs.json` 是單字與紀錄的 canonical 來源。
每日 21:00 溫習及星期日 17:00 總複習完成後，新的單字／總結會：

1. 追加到 `data/vocab.json`（去重，以英文小寫為 key）及 `data/learning_logs.json`（新紀錄放頂部）；
2. 同步更新 `index.html` 入面嵌入的 `INITIAL_LEARNING_LOGS` 及 `STARTER_VOCAB`，令 hosted 網頁顯示最新內容；
3. 一次過推送到 `main` 分支，GitHub Pages 自動重新部署。

更新經 Muse 的 GitHub 連接推送，唔需要另外開 token。
