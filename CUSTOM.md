# herdr-core 客製版本

此 fork 以官方 master 為基礎，將 PASTE_GAP 預設值從 200 ms 改為 1500 ms，處理 Codex TUI 貼上後未提交的問題。未指定 paste_gap_ms 的終端，每次送出多等 1.3 秒；模板明確設定的值仍優先。

## 更新與建置

- Custom Windows workflow 每天台灣時間 04:23 左右檢查官方 master；GitHub 排程可能延遲。
- 有上游更新才自動建置；推送 master 或手動 Run workflow 也會建置。
- 先合併，再驗證客製預設、格式、既有 input 測試與 Windows 建置。全部成功後才推送合併並發布 ZIP。
- 合併衝突、客製預設遺失或檢查失敗時停止，保留原本已發布的版本。檢查 Actions 的失敗紀錄，修正後重新執行。
- 使用 GitHub 免費的標準 Windows runner；下載檔案放在 GitHub Releases。
- Fork 的 Actions 若顯示停用，先在 Actions 頁啟用。GitHub 可能在倉庫 60 天沒有活動後停用排程，屆時需重新啟用。

下載：https://github.com/eassnn003-dot/herdr-core/releases/latest

## Windows 使用

將 ZIP 完整解壓到自己的固定目錄，保留同層的 conpty 目錄。將該目錄放到使用者 PATH 前面，並在 herdr-app 的 settings.json 中以 core 指定該目錄的 herdr-core.exe；JSON 路徑可使用正斜線。

app 透過 hc connect 使用 core，這項延遲修改不需要重編 app。先停用 app 的自動更新；不要使用 app 的 Update herdr-core 或 hc update，它們仍會下載官方版本。客製版本以此 fork 的 Releases 更新。

更換已執行的 core 必須另外啟用新程式；只改 PATH 或覆寫檔案不會改變正在執行的行程。安排切換時間，不要在正在工作的 agent 上強制停止 core。

## Codex 驗收

切換至客製 core 後，開一個新 Codex 終端，執行 hc send <t> 'gap 驗證：無須回覆。' --json，並檢查 hc read <t> 與 hc get <t> --json。

通過標準：started 為 true、composer 清空，且未補 hc keys enter。雲端 input 測試與建置不代替這項本機 Codex 驗收。
