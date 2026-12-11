# 標案網站測試帳號實際操作報告

時間：2026-12-11T02:17:20.280Z
使用獨立匿名測試帳號；資料為非真實公司測試資訊。

| 測試 | 結果 | 資料庫或網頁回應 |
|---|---|---|
| 使用網站的一鍵測試帳號登入 | PASS | {"account_button":"訪客模式｜免註冊","screen":"11-login.png"} |
| 建立私人公司資料並儲存 | FAIL | "page.waitForFunction: Timeout 10000ms exceeded." |
| 新增公司實績並查回清單 | FAIL | "page.waitForFunction: Timeout 10000ms exceeded." |
| 從真實標案詳情加入私人追蹤 | PASS | {"button":"移除追蹤 機關統計 複製此案專屬連結 資料 API ↗ 政府原始公告 ↗","screen":"14-save-case.png"} |
| 官方資料缺漏補抓請求 | FAIL | "page.waitForFunction: Timeout 12000ms exceeded." |
| 案件詳情：儲存投標評估 | FAIL | "page.waitForFunction: Timeout 15000ms exceeded." |
| 案件詳情：新增待辦事項 | FAIL | "page.waitForFunction: Timeout 16000ms exceeded." |
| 案件詳情：直接上傳私人文件 | FAIL | "page.waitForFunction: Timeout 24000ms exceeded." |
| 下載單案私有文件並確認原始位元內容 | FAIL | "locator.waitFor: Timeout 18000ms exceeded. Call log: - waiting for locator('#detailContent .ti-prep-panel:not([hidden])').getByRole('button', { name: '下載文件' }).first() to be visible" |
| 標書條款：公司實績候選比對並保存 | FAIL | "未找到原文資格與公司資訊系統實績的候選比對：比對未完成：Could not find the table 'public.ti_company_assets' in the schema cache" |
| 監控：新增測試用競品條件 | FAIL | "page.waitForFunction: Timeout 15000ms exceeded." |
| 報表：建立每日測試排程 | FAIL | "page.waitForFunction: Timeout 14000ms exceeded." |
| 私人資料跨帳號隔離測試 | FAIL | "page.waitForFunction: Timeout 25000ms exceeded." |
| 返回頁面：確認私人公司資料跨頁保存 | FAIL | "page.waitForFunction: Timeout 15000ms exceeded." |
| 投標績效統計只計入自行記錄的已結案結果 | PASS | {"initial":["1","0","0","—"],"won":["1","1","1","100.0%"],"lost":["1","1","0","0.0%"],"reset":["1","0","0","—"],"screen":"22-private-bid-outcomes.png"} |
| 刪除單案私人文件並確認已從資料庫移除 | FAIL | "locator.waitFor: Timeout 18000ms exceeded. Call log: - waiting for locator('#detailContent .ti-prep-panel:not([hidden])').getByRole('button', { name: '刪除文件' }).first() to be visible" |
| 清理本次測試帳號下的私人測試資料 | PASS | {"cleanup":{"ti_detail_requests":"Could not find the table 'public.ti_detail_requests' in the schema cache","ti_qualification_checks":"Could not find the table 'public.ti_qualification_checks' in the schema cache","ti_report_jobs":"Could not find the table 'public.ti_report_jobs' in the schema cache","ti_report_schedules":"Could not find the table  |

頁面 JS 例外：0
未實測 Email/LINE 對外寄達，也沒有建立真實採購契約。