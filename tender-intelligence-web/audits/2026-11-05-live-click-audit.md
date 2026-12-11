# 台灣標案平台正式網站公開操作稽核

測試時間：2026-12-11T02:13:44.631Z
測試環境：GitHub Actions Playwright Chromium，未登入；實際開啟 GitHub Pages。

| 情境 | 結果 | 觀察 |
|---|---|---|
| 首頁與五大功能區 | PASS | {"http":200,"title":"台灣標案情報中心｜OpenData Lab","groups":["⌕ 找標案","◎ 我的商機","▤ 市場情報","▣ 投標管理","▧ 文件與資格","⚙ 提醒與設定"],"kpi":"HF 公開資料 95,821 案；目前有明確截止時間 2,719 案（2.8%）。「確認尚未截標」與「三日內截止」只計入有原文證據者，不能據此推斷其餘案件已截止。最後成功同步（台灣時間）：2026/11/23 16:54:14。注意：最近同步已超過兩小時，請核對資料說明。","screenshot":"01-home.png"} |
| 首頁最新公告分頁與真實資料備援 | PASS | {"cards":30,"info":"最新已收錄案件｜符合 95,821 件案件｜本頁 30 件（每個案件僅顯示一筆，依機關與案號去重；非全國完整資料）｜全部篩選與排序先在資料庫完成","pagination":"第 1 / 3195 頁","screenshot":"01b-latest.png"} |
| 標案搜尋：資訊系統 | PASS | {"info":"標案名稱：資訊系統｜全庫篩選｜符合 346 件案件｜本頁 30 件（每個案件僅顯示一筆，依機關與案號去重；非全國完整資料）｜全部篩選與排序先在資料庫完成","cards":30,"sample":"116年警政資訊系統維護案 正式招標・欄位待核實 內政部警政署 · 勞務 · 案號 CL11601 最近公告 2026/11/23 · 公告類型：經公開評選或公開徵求之限制性招標公告 · 官方截止日待確認 · 同案公告 1 筆 命中：標案名稱 查看案件與公告歷程政府原始公告 ↗ 公開預算 預算尚待補抓／核對 ☆ 洲際儲運所輸儲整合資訊系統三區功能擴充工作 正式招標・欄位待核實 台灣中油股份有限公司 · 勞務 · 案號 UEC140400","screenshot":"02-search.png"} |
| 跨頁搜尋不漏案也不重複來源頁 | PASS | {"firstPage":30,"secondPage":30,"overlap":0,"info":"第 2 / 12 頁","screenshot":"02a-pagination.png"} |
| 首頁全文搜尋的全庫類別與預算篩選 | PASS | {"info":"標案名稱：資訊系統｜全庫篩選｜符合 13 件案件｜本頁 13 件（每個案件僅顯示一筆，依機關與案號去重；非全國完整資料）｜全部篩選與排序先在資料庫完成","cards":13,"invalid":0,"screenshot":"02b-filtered.png"} |
| 進階搜尋無條件開啟與資料庫真實分頁 | PASS | {"status":"實際已入庫資料符合條件 95,821 件｜本頁 30 件，0 件有原公告履約地。 未完成回填或來源 API 失敗的日期不在搜尋結果內；未知金額與履約地不會被猜測。","first":"./?case_unit=01993858&case_no=NTCS115-24","second":"./?case_unit=3&case_no=ex11513","page":"第 2／3195 頁（每頁最多 30 件）","screenshot":"02c-recent-advanced.png"} |
| 進階搜尋：資安維護最低一百萬 | PASS | {"status":"實際已入庫資料符合條件 0 件｜本頁 0 件，0 件有原公告履約地。 未完成回填或來源 API 失敗的日期不在搜尋結果內；未知金額與履約地不會被猜測。","caseCount":0,"screenshot":"03-advanced.png"} |
| 商機雷達：跨日搜尋 | FAIL | "page.waitForFunction: Timeout 50000ms exceeded." |
| 市場情報：廠商查詢 | PASS | {"summary":"已入庫來源資料 10 筆公告；本次載入去重 10 件（第一頁）","cards":10,"sample":"承租台糖公司所有高雄市橋頭區橋子頭段1142、1142-2、1142-7地號土地案 已決標 國營臺灣鐵路股份有限公司 · 未分類 · 案號 RAY1151118 最近公告 2026/11/19 · 公告類型：決標公告 · 同案公告 1 筆 查看案件與公告歷程政府原始公告 ↗ 公開預算 預算尚待補抓／核對 ☆ 臺中市烏日區新榮和段143地號土地租賃案(第3批) 已決標 臺中市政府住宅發展工程處 · 未分類 · 案號 11509300961 最近公告 2026","screenshot":"05-vendor.png"} |
| 市場行情：未分類逐月趨勢 | FAIL | "市場趨勢尚未產出：市場趨勢查詢失敗：Could not find the function public.ti_market_trends_v1(p_agency, p_group, p_months) in the schema cache" |
| 訪客公司資料及私人身分狀態 | PASS | {"guestAuthenticated":true,"companyFields":2,"status":"訪客也可保存私人公司資料。","screenshot":"07-company.png"} |
| 監控與自動報表入口 | PASS | {"keyword":1,"competitor":1,"report":1,"screenshot":"08-alerts.png"} |
| 指定真實標案深連結與六分頁 | PASS | {"http":200,"mainTabs":["案件重點","公告歷程","行情與競爭","投標準備"],"prepTabs":["評估與決策","資格與標書","待辦與分工","履約與保證金","成本與工時","服務建議書"],"drawer":true,"screenshot":"09-case.png"} |
| 監控與通知四分頁操作 | PASS | {"tabs":["標案監控","競品追蹤","自動報表","通知設定"],"screenshot":"11-monitor-tabs.png"} |
| 手機側欄與商機雷達 | PASS | {"radar":true,"horizontal_overflow":false,"scroll_width":390,"overflowing":[],"screenshot":"10-mobile.png"} |

頁面 JS 例外：0
網路失敗請求：3

未登入的私人資料 CRUD 與發送通知不屬於本次驗收。