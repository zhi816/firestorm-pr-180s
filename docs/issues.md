# 問題與缺陷清單（Issues）

> 本檔登記查核或測試發現之程式缺陷、版面跑版、API 異常與規格前後矛盾，格式與規則見 [AGENTS.md](../AGENTS.md) 第六章第 3 節。標題五段依序為：編號、狀態（`open` / `fixed` / `wontfix`）、相對於倉庫根目錄之檔案路徑、位置或模組、問題類型。
>
> 修正時就地改狀態並追加 `- **處理**：` 行，不得刪除條目；新增前以 `python3 .agents/skills/git-sync-guardian/scripts/stage_issues.py --next-id` 取號。本檔不分節，只放尚未結案條目；已結案條目由 `archive_issues.py` 統一搬至 [docs/issues/closed/](issues/closed/)。查詢特定檔案問題請執行 `python3 .agents/skills/project-audit/scripts/issues_for.py <目標>`。
