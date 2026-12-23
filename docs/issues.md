# 問題與缺陷清單（Issues）

> 本檔登記查核或測試發現之程式缺陷、版面跑版、API 異常與規格前後矛盾，格式與規則見 [AGENTS.md](../AGENTS.md) 第六章第 3 節。標題五段依序為：編號、狀態（`open` / `fixed` / `wontfix`）、相對於倉庫根目錄之檔案路徑、位置或模組、問題類型。
>
> 修正時就地改狀態並追加 `- **處理**：` 行，不得刪除條目；新增前以 `python3 .agents/skills/git-sync-guardian/scripts/stage_issues.py --next-id` 取號。本檔不分節，只放尚未結案條目；已結案條目由 `archive_issues.py` 統一搬至 [docs/issues/closed/](issues/closed/)。查詢特定檔案問題請執行 `python3 .agents/skills/project-audit/scripts/issues_for.py <目標>`。

### FP-003 | fixed | worker/src/index.js | 公用 AI 線路 /crowd、/judge | API異常
- **問題**：2026-12-16 00:50 前後（臺北時間），在本機與正式網址 <https://zhi816.github.io/firestorm-pr-180s/> 各實測一局，公用線路 `/crowd` 與 `/judge` 皆回 HTTP 502，內容為 `{"error":"upstream_http","diag":{"model":"deepseek/deepseek-v4.1-flash-fast","reasoning_effort":"off"}}`；`/health` 仍回 ready，所以畫面顯示「AI 模式」，但每局都改走離線判讀。代表 Worker 呼叫 Command Code Provider API 時上游回非 200，可能是金鑰失效、額度用完或模型名稱異動，需由使用者到 Cloudflare 與 Command Code 後台確認。
- **依據**：[實作規格書.md](dev/實作規格書.md) 第七章公用線路應能回傳判讀 JSON；離線退回機制運作正常，遊戲仍可完整遊玩。
- **關聯**：TD-006
- **發現於**：docs/log.md [2026-12-16 00:52]（Claude Code by Anthropic）
- **處理**：2026-12-16 使用者改用 Google AI Studio 金鑰（`GEMINI_API_KEY`），分支 `claude/gemini-relay` 已合併並部署至 Worker。2026-12-24（Antigravity by Google DeepMind）實測 `/health` 回 `ready:true`、`provider:"gemini"`，但 `/crowd` 仍有約 45% 機率回 `502 upstream_bad_json`（20 次失敗 9 次）；加入不含內容的 `diag` 結構診斷（`446524b`）後確認失敗樣本 5/5 皆為 `gemini-3.1-flash-lite` 在陣列結尾漏掉 `]`（`quote_count:14`、`err_pos === content_chars - 1`、`char_at:"brace"`、`char_prev:"control"`）。於 `worker/src/index.js`（`0b08494`）與 `index.html` 自備 Key 路徑補上 `response_format: { type: "json_object" }`（若上游回 400/422 自動拿掉參數重試），實測 `/crowd` 16/16（平均 1.92 秒，涵蓋全部 10 則事件）、`/judge` 5/5（平均 1.67 秒）全數回 200 合法 JSON。
