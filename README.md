# 咖必圖書館・館藏查詢

咖必冊店官網「咖必圖書館」頁面（kapi.qdm.tw/pages/library）用的網頁，用 iframe 嵌在 QDM 自訂頁面裡。

- 網址：https://kapi-tshehtiam.github.io/kapi-books/
- 資料：Google Apps Script「咖必圖書館 館藏查詢 API」（老闆帳號，只讀館藏、只寫「會員申請」分頁）
- 改完檔案：到 QDM 自訂頁面，把嵌入碼的 `var V` 數字加 1
- 嵌入訊息：kb-height（高度）、kb-top（捲回頂端）、kb-route（網址參數 q／tab）、kb-event（GA／FB 事件）
- 網址參數：`?q=關鍵字` 直接搜尋；`?tab=apply` 直接開申請表
