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

## 主播斷線（LIVE_STREAM_OFFLINE）與未合併暫存檔

- 觀看頁 `playabilityStatus.status = LIVE_STREAM_OFFLINE`、`reason = "We're experiencing technical difficulties."`，但 `liveBroadcastDetails.isLiveNow = true`：主播暫時斷線，不是關台、私人、地區或 IP/cookie 封鎖。換 client（web/tv/ios 等 8 種實測皆同錯）、cookie 或 IP 都不會恢復；對照組其他直播與 VOD 可正常取得格式（2026-12-26 實測）。SABR 下載器本身會等待，主播用同一直播恢復後會接續錄影，本來不需要中斷。
- 五分鐘無檔案變化 watchdog 過去直接強制中斷（`Kill(entireProcessTree: true)`），yt-dlp 來不及 finalize/merge，只留下 SABR sequence 暫存檔：每格式一個 `<base>.f<format>.mkv.sq<seq>.part` 加同名 `.mkv.state`。內容留在暫存日期夾，直到每日清理（>2 天且 1 天內無寫入才刪，見上）。yt-dlp 自己報錯退出也會留 `.part` 且不合併（2026-12-24 實例：停寫不到 2 分鐘就重錄，不是五分鐘 watchdog；具體錯誤因容器 log 已刪而未知）。
- 手動搶救（B 上線前的作法，仍適用於已在暫存夾的舊檔）：在清理前把該場 `.part` 用硬連結（`cp -l`）複製到非日期命名資料夾（如 `rescue_<videoId>`，避開 `202?????` 清理樣式），再用 ffmpeg 合併：`-i <video>.part -i <audio>.part -map 0:v:0 -map 1:a:0 -c copy`（與 yt-dlp merger 相同參數；2026-12-24 的檔案由使用者執行，未驗證播放同步）。錄影容器還在跑時把合併檔放回原日期夾，收尾會自動搬到保存區。新錄影走 B 自動補救，不需要手動這步。
- 進度 log 停印不代表該格式停寫：2026-12-26 事故中 video 進度行停在 22:30:50，但 `.f303...part` 實際寫到 22:49（9.18→9.5GB）。watchdog 只看總檔案大小，單一格式停寫要看各檔 mtime/大小才發現。此為已發現未修問題；同一容器重錄後不重啟十小時換手計時也是已發現未修問題。
- 修復 A+B+C 已於 2026-12-26 在 branch `fix/youtube-stalled-recording-merge` 實作並出貨：兩個 commit `e062537`（fix：中斷保檔，`YouTube.cs`、`YouTubeRecordTests.cs`、`README.md`）、`c477bbd`（feat：異常結束保留容器），`--no-ff` 合併回 `master` 為 `432a67c` 並 push，分支已刪，工作區子模組指標同步為 `de24f78`（見下「驗證與部署」；錄影主機是否已拉新 image 仍需查）：
  - A 溫和中斷：非 Windows 首次停滯 5 分鐘送 `process.Kill(Signum.SIGINT)` 並重設計時，yt-dlp 自行收尾合併（合併時檔案大小變化沿用既有檢查，不誤殺）；再停滯 5 分鐘、或 Windows，才 `Kill(entireProcessTree: true)`。
  - B 自動補救：`GetPendingMergeSources(directory, fileName, videoId)` 選來源（最終檔存在回空；有完成檔 `{fileName}.f{id}.{ext}` 用它，否則 `sqi` 在最前、`sq{n}` 按整數數值排序；忽略 `.state`、`.sg*.part` 與未知結尾），`MergeIncompleteRecordings` 以 ffmpeg `-c copy` 先寫 `.merge.mkv`，exit 0 才 `File.Move` 成 `{fileName}.mkv`，失敗刪 `.merge.mkv`、保留 `.part` 且不中斷其他 `fileName`。只處理本程序錄過的 `fileName` 清單（`recordedFileNames`），絕不可掃整個資料夾找 `videoId`：十小時交接時另一容器可能在同資料夾錄同場。來源 0 個安靜略過，格式不齊要 `Log.Warn`。`MergeIncompleteRecordings(directory, videoId, fileNames)` 是 `public static`，不讀 static `tempPath`/`videoId`；`BuildMergeArguments` 的 `-map` 依輸入數產生（影像在前、聲音在後，單一輸入不加 `1:v?`/`1:a?`）。ffmpeg 只重導 stderr、持續讀取並用加鎖 Queue 只留最後 20 行，成功不印、失敗才寫 log 並記 exit code（解掉每片段重複 MOOV 警告刷滿 log 的問題）。
  - HLS 退路（2026-12-26 審查後補做）：沒有最終檔、也沒有可用 `.f{id}` 來源時，`GetPendingMergeSources` 退回找唯一的 `{fileName}.{ext}.part`（排除 `.f303.mkv.part` 等串接半成品、`.part-Frag`、`.ytdl`、`.temp.mkv`、`.merge.mkv`）；單一 `.f{id}` 格式仍交呼叫端警告略過，不當單輸入合併。
  - C 錄到東西（`isReceiveDownload`）時，即使後來轉私人/會限/刪除也照常補救與搬檔（私人/刪除進 unarchived、會限進 member_only；Bot 對結束/刪除通知去重，從未錄到東西時行為不變）。
  - 已知限制：容器被砍/主機重開機時 B 不執行，`.part` 約 2 天後清除；A 合併期間（約 10GB 可能數分鐘）不錄影，主播剛好回來會漏該段；`GetPendingMergeSources` 只看最後一次的 `tempPath`，改期換過日期夾時舊夾殘留檔不會被補救（與原 `MoveVideo` 一致）；成功後不刪 `.part`（交清理）。
  - 命名：基底名來自我們的 `-o` 模板可預測；`.sq<seq>.part` 後綴是 bashonly SABR 命名，Dockerfile 已釘版 `ab909a8`，升級 base image 時要重新核對。yt-dlp 正常收尾是 `sqi`+依序 `sq` 位元串接成 `.part` 再改名、刪 sq、ffmpeg 合併；串接中途的 `{fileName}.f303.mkv.part` 是半成品，不可當來源（`sq` 片段才是完整的）。
  - 未採 C-舊案（確認斷線就不中斷並設上限）、D（清理保護+通知），需要時再評估。
- 2026-12-26 審查（無嚴重問題）留的後續皆已於同日補做並隨上述 commit 出貨：(1) HLS 單一 `.part` 退路（見 B；背景：Ubuntu noble ffmpeg 6.1.x 在播放清單停更約 17 秒自行正常結束，2025-12 版 ffmpeg 收到 `q` 60 秒未結束）；(2) ffmpeg stderr 只留最後 20 行、失敗才印；(3) 新增 4 個測試（含 `.f{id}.mkv.part` 與 sq 並存時選 sq、HLS 單一 `.mp4.part` 與排除其他殘留、單輸入參數、`MergeIncompleteRecordings` 0-byte 失敗路徑）。審查後這批修改只有實作者自看，未再送審。
- `IsLiveEnd` 遇 API 例外視為未關台是刻意設計：重錄帶 `--match-filters is_live`，不會把已結束的直播從頭再抓一次。
- 來源對照：bashonly SABR `ab909a8` 的 `_fd.py` 約 500–511 行把 `LIVE_STREAM_OFFLINE` 註解為主播斷線、可能很快回來；`stream.py` 的 stall 檢查在 heartbeat 仍顯示直播時會繼續等，heartbeat 不再 live 且接近 broadcast head 才判定結束。

## 錄影容器刪除與 log 留存

- 錄影容器收尾時，`YouTube.cs` 在確認關台後 publish Redis `streamTools.removeById`（payload 為 `Environment.MachineName`），訂閱端隨即移除容器；容器一刪，其 Docker log 也消失，正式機 Loki 沒有收錄影容器的 log，所以事後無法回看 yt-dlp 為何異常退出（2026-12-26 會話確認）。
- 2026-12-26 已實作並出貨（commit `c477bbd`）：每次 yt-dlp 結束記錄 `Log.Info($"yt-dlp 結束，exit code: {exitCode}")`；任一段錄到資料（`isAttemptRecording`）後以非 0 結束設 `hasAbnormalExit = true`，收尾在確認關台（`IsLiveEnd` 為 true）的路徑優先 `Log.Warn` 保留容器、不發 `streamTools.removeById`，不受 `InDocker`／`isDisableRedis` 限制（沒錄到資料的失敗不算，例如重錄時直播已結束；正常結束走原刪除路徑）。用結束代碼比搜尋 `ERROR` 文字可靠；缺點是保留容器要手動刪，操作者看到容器留著先看 log 再刪。查保留容器時可濾掉進度行：`docker logs <容器> 2>&1 | grep -v 'frag '`。README 已註明 B 也會合併 yt-dlp 自己報錯退出留下的檔案、異常結束時容器保留待手動刪除。仍未解：2026-12-24 有場次 yt-dlp 自己退出的原因未知（測試時碰過一次 PO Token 錯誤退出，但測試環境無 bgutil，不能當同一個原因）；新版上線後靠保留容器的 log 查。

## 驗證與部署

- 測試環境（2026-12-26）：`local-vm` 已不可用（公司電腦環境沒了）。錄影單測改在正式機用既有連線（見 [[grafana-production-query-access]]，連線憑證不存記憶）跑隔離測試容器：不連 Redis、獨立暫存資料夾，只錄影、不影響正式錄影；一旦傳入 Redis 訂閱就可能影響正式環境。
- 2026-12-26 A+B+C+保留容器：`dotnet build` 0 警告 0 錯誤，單元測試 79 全過（65 基準 → 75 → 新增 4 個 HLS/exit-code 相關 `[Fact]`；曾以不存在的 `GetPendingMergeSources` 先看測試失敗 CS0117）。merge 回 `master` 後重跑仍 79 全過。審查者在暫存副本重跑 75 全過，並以真實 ffmpeg 6.1.1 與 2025-12 版呼叫 `MergeIncompleteRecordings` 測 7 種 SABR 情境（正常/缺片段/串接一半/合併一半/影像尾截斷都成功；0-byte 影像失敗且清掉 `.merge.mkv` 保留原檔；單一格式略過並警告）。0-byte 失敗測試不分「ffmpeg 不存在」或「exit 非 0」路徑。
- 2026-12-26 E2E（正式機測試容器，不連 Redis、替身 yt-dlp／手動信號情境，全數通過）：主播斷線停滯 5 分鐘送 SIGINT → yt-dlp 自行合併、exit 0、正常搬檔且不標記保留；停滯強制砍掉後轉私人 → 補救成功搬檔（此格為保留容器改動前的版本測）；yt-dlp 異常退出（手動 TERM，exit 143）→ 補救成功、18 分鐘（1118 秒）檔完整 decode、標記保留容器；HLS 被 kill -9 → 單一 `.part` 補救成功、標記保留，只有最後一格聲音不完整。來源 `.part` 保留交清理。限制：「不發 `streamTools.removeById`」因測試未連 Redis 只讀碼確認；PO Token 錯誤退出情境未重現（改以手動 TERM 代理），2026-12-24 退出原因仍未知（見上）。
- 2026-12-26 已出貨：`e062537` + `c477bbd` merge 為 `master` `432a67c` 並 push `origin/master`，工作區子模組指標同步 `de24f78` 亦 push（取代同日較早的 `6ca7310`／`89b8c08` 改期修正）。`.github/workflows/docker-image.yml` 在 push 任何分支時由 metadata-action 以 `type=ref,event=branch` 建置 `jun112561/stream-record-tools:master`；該次建置結果與錄影主機是否已拉新 image 在會話結束時未確認，部署現況需另行查，不可假設正式環境已採用。
- 2026-12-25：`dotnet test tests/StreamRecordTools.Tests` 通過 65 個測試；`dotnet build StreamRecordTools.sln -c Release` 成功，0 警告、0 錯誤。
- CHZZK 單場錄影的暫存與收尾流程另見 [[bot-chzzk-recording]]。
