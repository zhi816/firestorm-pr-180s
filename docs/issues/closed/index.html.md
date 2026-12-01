# 已結案問題：index.html

> 本檔收錄 [index.html](../../../index.html) 已結案（`fixed` / `wontfix`）之問題條目，由 `archive_issues.py` 自 [docs/issues.md](../../issues.md) 搬入；條目內容原封不動，僅相對連結已換算為本檔位置。本檔只追加，不修改已歸檔條目；同一處再出問題時於 docs/issues.md 開新編號並加「關聯」行。

### FP-002 | fixed | index.html | Cubic11 像素字型子集 | 介面跑版
- **問題**：`index.html` 沿用樣張 v3 內嵌之 Cubic 11 子集，只含樣張用過的字；正式版事件、留言與新聞卡標題中許多字不在子集內，瀏覽器改以 Noto Sans TC 補字，同一行混用兩種字型，新聞卡 Canvas 上尤其明顯（例如「純情」「紀錄」）。
- **依據**：[美術設計規格書.md](../../art/美術設計規格書.md) 第四章「像素字【定案】」：正式版只把頁面用到的字做成子集並以 base64 內嵌。
- **關聯**：TD-007
- **發現於**：2026-11-25 第一版截圖檢查（Claude Code by Anthropic）。修法：取得 Cubic 11 完整字型檔，以 `index.html` 與事件庫全部用字重新產生子集（約數千字，檔案會變大，須評估大小）。
- **處理**：2026-11-25，Claude Code by Anthropic。經使用者同意，自官方倉庫取得 Cubic 11 v1.451 完整字型（不進版控），新增 [`font_subset.py`](../../../.agents/skills/game-build-pipeline/scripts/font_subset.py) 以 `index.html` 實際用字重做子集：由 664 字增為 1288 字，woff2 由約 29KB 增為約 53KB，`index.html` 約增加 32KB；依使用者選擇只嵌用到的字，不嵌完整字型。字型本身沒有的 `▮▶▸` 與顏文字 `ꉂ𐤔` 仍由系統字型顯示。以內建瀏覽器實測：頁面 1144 個中文字全部由 Cubic 11 繪製，新聞卡（含原本缺字的「純情」「紀錄」）與診斷書不再混用字型，`verify_app.js` 桌面與手機 FAIL 0。日後新增文字以 `font_subset.py --check` 檢查（已寫入 game-build-pipeline S3）。
