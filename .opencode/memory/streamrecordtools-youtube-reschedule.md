---
name: StreamRecordTools YouTube recording lifecycle
description: Rescheduled recording folders, temporary-file cleanup, and validation
---
# StreamRecordTools YouTube 錄影生命週期

## 日期資料夾與改期

- `YouTube.StartRecord` 每次開始錄影嘗試時重算暫存與輸出日期資料夾。一般排程會在預定開播前約 1 分鐘啟動。
- 改期後重新等待時使用新日期資料夾。中斷後重錄沿用原資料夾，避免跨午夜後只搬到新資料夾而漏掉前段檔案。
- 開始每次嘗試時會先建立資料夾，再檢查直播是否結束。`GetRecordedVideoFiles` 遇到不存在的資料夾會回傳空陣列，避免收尾搬檔時因路徑不存在而崩潰。
- 2026-12-18 的改期事故中，直播在開始錄影前已刪除；暫存目錄在等待期間被清理，舊版收尾找不到該路徑而崩潰，並非漏錄一場實際開播的直播。

## 暫存清理與檢查競態

- 訂閱端只清理超過 2 天的日期資料夾；刪除前 `HasRecentWrite` 會檢查目錄內檔案最近 1 天的最後寫入時間。有近期寫入就保留，避免清除長時間直播仍在寫入的暫存檔。
- 每小時的直播檢查在 API 回應後再次確認錄影是否已開始，避免 API 等待期間剛好開錄而被判定為未開播並中止。錄影狀態約每 10 秒更新，因此仍有最長約 10 秒的競態空窗。
- 日期計算單元測試驗證改期換資料夾與重錄沿用目錄，但沒有驗證錄影迴圈會重新呼叫計算函式；曾把呼叫端改成只初始化一次的變體，測試仍全過。缺少完整錄影迴圈回歸測試是已知限制。

## 驗證與部署

- 2026-12-25：`dotnet test tests/StreamRecordTools.Tests` 通過 65 個測試；`dotnet build StreamRecordTools.sln -c Release` 成功，0 警告、0 錯誤。
- 同日修正已推到 StreamRecordTools `master`（`6ca7310`），工作區子模組指標為 `89b8c08`。當時 Docker image CI 還在排隊，NAS 的錄影容器尚待更新；部署現況需另行確認，不可假設正式環境已採用修正。
- CHZZK 單場錄影的暫存與收尾流程另見 [[bot-chzzk-recording]]。
