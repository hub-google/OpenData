# 台灣標案平台正式網站公開操作稽核

測試時間：2026-12-11T02:11:39.246Z
測試環境：GitHub Actions Playwright Chromium，未登入；實際開啟 GitHub Pages。

| 情境 | 結果 | 觀察 |
|---|---|---|
| 首頁與五大功能區 | FAIL | "locator.waitFor: Timeout 15000ms exceeded. Call log: - waiting for locator('#searchForm') to be visible " |
| 首頁最新公告分頁與真實資料備援 | FAIL | "locator.click: Timeout 15000ms exceeded. Call log: - waiting for locator('[data-view=\"search\"]').first() " |
| 標案搜尋：資訊系統 | FAIL | "locator.click: Timeout 15000ms exceeded. Call log: - waiting for locator('[data-view=\"search\"]').first() " |
| 跨頁搜尋不漏案也不重複來源頁 | FAIL | "locator.click: Timeout 15000ms exceeded. Call log: - waiting for locator('[data-view=\"search\"]').first() " |
| 首頁全文搜尋的全庫類別與預算篩選 | FAIL | "locator.click: Timeout 15000ms exceeded. Call log: - waiting for locator('[data-view=\"search\"]').first() " |
| 進階搜尋無條件開啟與資料庫真實分頁 | FAIL | "locator.click: Timeout 15000ms exceeded. Call log: - waiting for locator('[data-view=\"advanced\"]').first() " |
| 進階搜尋：資安維護最低一百萬 | FAIL | "locator.click: Timeout 15000ms exceeded. Call log: - waiting for locator('[data-view=\"advanced\"]').first() " |
| 商機雷達：跨日搜尋 | FAIL | "locator.click: Timeout 15000ms exceeded. Call log: - waiting for locator('[data-view=\"radar\"]').first() " |
| 市場情報：廠商查詢 | FAIL | "locator.click: Timeout 15000ms exceeded. Call log: - waiting for locator('[data-view=\"vendors\"]').first() " |
| 市場行情：未分類逐月趨勢 | FAIL | "locator.click: Timeout 15000ms exceeded. Call log: - waiting for locator('[data-view=\"analytics\"]').first() " |
| 訪客公司資料及私人身分狀態 | FAIL | "locator.click: Timeout 15000ms exceeded. Call log: - waiting for locator('[data-view=\"company\"]').first() " |
| 監控與自動報表入口 | FAIL | "locator.click: Timeout 15000ms exceeded. Call log: - waiting for locator('[data-view=\"alerts\"]').first() " |
| 指定真實標案深連結與六分頁 | FAIL | "locator.waitFor: Timeout 30000ms exceeded. Call log: - waiting for locator('#detailContent .ti-case-tabs [role=\"tab\"]').first() to be visible " |
| 監控與通知四分頁操作 | FAIL | "locator.click: Timeout 15000ms exceeded. Call log: - waiting for locator('[data-view=\"alerts\"]').first() " |
| 手機側欄與商機雷達 | FAIL | "locator.click: Timeout 15000ms exceeded. Call log: - waiting for locator('#mobileMenu') " |

頁面 JS 例外：0
網路失敗請求：0

未登入的私人資料 CRUD 與發送通知不屬於本次驗收。