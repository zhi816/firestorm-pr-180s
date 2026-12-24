# 討論與決策紀錄

依時間排序，新的條目加在最下面，舊條目不改寫。格式和類型說明見 [AGENTS.md](../AGENTS.md) 第六章第 2 節（2026-11-07 及以前之舊條目保留原格式不回溯修改）。

---

## [2026-11-06] 產出 | 提案與實作規格書

- 完成期末專案提案、程式實作規格書、三張流程圖。
- 核心架構：單一 `index.html`、GitHub Pages、Groq / Gemini API、離線資料備援。
- 影響文件：[期末專案提案.md](proposal/期末專案提案.md)、[實作規格書.md](dev/實作規格書.md)

## [2026-11-06] 決策 | 工作順序：先定畫面清單，再程式灰盒與美術並行

- 狀態機（TITLE → CRISIS → DRAFT → AUDITING → REVISE → RESULT）就是畫面清單。
- 程式先做灰盒版，顏色字型全部寫成 CSS 變數；美術之後只改變數，不用重寫程式。
- 影響文件：[美術設計規格書.md](art/美術設計規格書.md) 第〇章

## [2026-11-06] 產出 | 美術設計規格書 v1

- 方向：擬真介面（模仿社群 App、新聞台、系統通知），幾乎不需要插畫。
- 每個遊戲狀態一個主色，沿用流程圖的紅、藍、紫、綠。
- 內容：Design Token、15 個元件、素材清單、動畫、Canvas 新聞卡 1200×675 版型、響應式、美術檢核表。
- 版權原則：真實品牌只參考版型，不用台標、Logo、真人照片，新聞台和平台用虛構名稱。
- 影響文件：[美術設計規格書.md](art/美術設計規格書.md)

## [2026-11-06] 決策 | 加入「道歉影片預覽」當主視覺

- 主角是 YouTuber，影片形式本來就是策略選項，所以中欄上方放一個仿影片播放器。
- 用圖層疊加（背景、主角、律師、道具、字幕、介面），依勾選的策略切換，不用每種組合各畫一張。
- 粉絲數＝訂閱數；公審時倒讚數飆升；右欄留言＝影片留言區。
- 影響文件：[美術設計規格書.md](art/美術設計規格書.md) 第四之一章

## [2026-11-07] 討論 | 外部設計工具評估

- **Anthropic Design 外掛**：設計審查、無障礙檢查、UX 文案有用，但要先有畫面才派得上用場；連接器多為團隊工具，用不到。
- **Taste Skill**：專做公司官網、形象頁（捲動式版面、真實照片），跟遊戲畫面方向衝突，不採用。若之後要做「專題介紹頁」可再考慮。
- 結論：不另外找 skill，由規格書加上直接實作、截圖檢查來推進。

## [2026-11-07] 討論 | 美術風格五個方向

- 列出的方向：擬真介面、台式八卦週刊拼貼、迷因醜美學、復古電腦當機風、新聞直播棚。
- 曾提出混搭：寫聲明時是冷靜的作戰室，發布後外界反應用八卦週刊風格炸開。
- 核心問題：遊戲要偏「緊張」還是偏「好笑」。

## [2026-11-07] 決策 | 美術風格改為「像素 RPG × 社群」

- 由使用者提供的像素風 UI 參考圖觸發（取 UI 元件的感覺，不取奇幻世界觀）。
- 核心比喻：網路公審是一場 RPG 戰鬥。
  - 粉絲＝HP、炎上度＝怒氣條、廠商信任＝MP
  - 爆料＝Boss 登場、策略＝技能與道具、聲明稿＝必殺技
  - 6 種酸民＝6 隻敵人，留言＝攻擊訊息（「激進黑粉 使出了【退訂檢舉】！效果絕佳！」）
- 社群感靠內容結構維持：頭像＋暱稱＋內容＋愛心數、訂閱數、倒讚、LIVE 標籤。
- 場景道具用現代物件（手機、補光燈、筆電、麥克風），不用城堡寶劍。
- 中文像素字型用「俐方體 11 號」；長文字可能改用一般字型，待比較。
- 角色和頭像用程式畫點陣圖，不用圖檔。
- 影響文件：[美術設計規格書.md](art/美術設計規格書.md) 需改寫（尚未改）

## [2026-11-07] 產出 | 像素風格樣張 v1

- 可互動：切換策略會換影片圖層（黑底白字、鞠躬、律師、診斷書）、字幕即時預覽、按發布會播放 6 則留言攻擊、HP 和炎上條連動、字型切換比較。
- 發現：像素字在 12px、24px 最清楚，其他字級會糊。
- 使用者評價：整體完整、方向可行；手機版排版怪。
- 影響文件：[samples/像素風格樣張_v1.html](art/samples/像素風格樣張_v1.html)

## [2026-11-07] 討論 | 手機版排版改法

- 問題：電腦版是「一眼看完全部」，手機版只是拆成一長條往下捲，看不到血條在掉，戰鬥感和壓迫感都不見；打字時鍵盤會蓋住半個畫面。
- 提出的做法：
  1. 頂部固定精簡狀態列（倒數、HP、炎上度）
  2. 依遊戲階段只顯示當下需要的內容（爆料 → 寫聲明 → 公審 → 結局）
  3. 公審時留言像直播聊天室一樣疊在影片下半部飄上來
  4. 底部 RPG 分頁選單（爆料／指令／留言）
  5. 點輸入框進入專注寫稿模式，避開鍵盤
- 目前傾向：2 加 3，電腦版維持三欄不變。使用者同意先做手機版 v2 樣張試試。

## [2026-11-07] 決策 | 文件改用 LLM Wiki 架構整理

- 新增 `docs/` 分層：`proposal/`、`dev/`、`art/`、`assets/`、`archive/`。
- 新增 `README.md`（專案首頁）、`CLAUDE.md`（維護規則）、`docs/index.md`（目錄）、`docs/log.md`（本檔）。
- 早期 `.txt` 草稿移到 `archive/`，只讀不改。
- 不另開新規格書；既有規格書沿用並隨決策更新，討論過程統一記在本檔。

## [2026-11-07] 待辦 | 目前未決事項

- [ ] 手機版 v2 樣張（階段式畫面＋直播留言疊影片）
- [ ] 長文字用像素字還是一般字型
- [ ] 美術設計規格書改寫成像素 RPG 版本（配色、Token、元件、新聞卡都要改）
- [ ] 遊戲整體偏「緊張」還是偏「好笑」，尚未明確定案

## [2026-11-07] 產出 | 像素風格樣張 v2（手機版）

- 電腦版維持 v1 的三欄不變；寬度 760px 以下改成手機版。
- 手機版結構：
  - 頂部固定狀態列：倒數、HP（粉絲）、炎上度，被攻擊時 HP 數字短暫變成紅色扣血量。
  - 底部固定 RPG 分頁：爆料／寫稿／公審／說明，公審分頁有留言數紅點。
  - 一次只顯示一個階段：爆料（Boss 貼文＋三大質疑＋「接招！開始寫聲明」）→ 寫稿（小影片＋指令＋聲明稿）→ 公審（方形直播畫面＋留言疊在影片上＋對話框）。
  - 公審時影片改成方形直播畫面，留言像直播聊天室一樣從下方冒出，最多 3 則、每則 1 行。
  - 點聲明稿輸入框會隱藏指令區，讓字幕預覽和輸入框留在鍵盤上方。
  - 公審畫面有「緊急撤回修改」，按下回到寫稿（示範 Reflection 閉環）。
- 驗證：390×844 手機尺寸三個階段都在一個畫面內，不需要捲動，沒有橫向捲軸。
- 影響文件：[samples/像素風格樣張_v2.html](art/samples/像素風格樣張_v2.html)

## [2026-11-07] 待辦 | v2 之後

- [ ] 使用者確認手機版 v2 方向
- [ ] 結局畫面（新聞卡、診斷書）的像素版樣張
- [ ] 長文字字型、遊戲調性（緊張或好笑）仍未定案
- [ ] 美術設計規格書改寫成像素 RPG 版本

## [2026-11-07] 產出 | 像素風格樣張 v3（結局畫面）

- 在 v2 上加結局畫面，完整流程變成：爆料 → 寫稿 → 公審 → 結局。公審最後一則留言後約 3 秒自動進入結局。
- 結局畫面三塊：
  - **結局標題**：ENDING 編號、結局名稱、一句描述，外框顏色跟著結局變（身敗名裂紅、二度炎上橘、黑紅巨星紫、公關奇蹟綠）。
  - **像素新聞卡**：320×180 點陣繪製，放大 4 倍輸出成 1280×720 圖片。版面依美術規格書第七章：紅色突發條、網紅大頭照、獨家／爭議／暖聞標籤、黃底標題、傾斜印章、掉粉字幕條、名醫診斷跑馬燈。
  - **AI 公關名醫診斷書**：米黃紙張質感，跟深藍介面做出對比。內容有診斷、誠意分數與甩鍋指數條、致命敗筆（公關奇蹟改成「做對的事」）、名醫評語、掉粉統計。
- 每種結局的大頭照會變：身敗名裂去色、黑紅巨星戴墨鏡、公關奇蹟微笑不哭。
- 新聞卡改成「長按或右鍵存圖」：Artifact 預覽環境會擋下載按鈕，存圖片在任何地方都能用。正式版 `index.html` 部署到 GitHub Pages 後，可以再加下載按鈕。
- 電腦版結局是蓋在畫面上的全螢幕層，可以「回到公審」或按 Esc；手機版是第 5 個分頁「結局」。
- 樣張有「預覽其他結局」切換，正式版要拿掉。
- 驗證：電腦 1360 寬、手機 390 寬都沒有橫向捲軸，沒有錯誤。
- 影響文件：[samples/像素風格樣張_v3.html](art/samples/像素風格樣張_v3.html)

## [2026-11-07] 待辦 | v3 之後

- [ ] 使用者確認結局畫面方向
- [ ] 長文字字型、遊戲調性（緊張或好笑）仍未定案
- [ ] 美術設計規格書改寫成像素 RPG 版本（樣張 v1～v3 的內容整理進規格書）
- [ ] 開始做正式的 `index.html`

## [2026-11-07] 決策 | 美術設計規格書改寫為 v2 像素 RPG 版【暫定】

- 使用者同意先把樣張 v1～v3 的內容寫入規格書，但要標註「暫定」。
- 新增章節標示：【定案】【暫定】【未定】，並寫進 [CLAUDE.md](../CLAUDE.md) 的寫作慣例。
- 【定案】：像素 RPG × 社群方向、RPG 對照表、社群感保留方式、現代場景不用奇幻物件、工作方式、像素字型用俐方體 11 號、版權原則。
- 【暫定】：Token 數值、字級、元件、道歉影片圖層、角色點陣圖、動畫、電腦與手機版面、結局畫面、音效、檢核清單。
- 【未定】：遊戲調性（緊張或好笑）、長文字字型。
- 與 v1 的差異：取消「每個遊戲階段換整體主色」，改成固定深夜藍介面，結局才用結局色收尾。
- v1 規格書移到 archive 封存，不再修改。
- 影響文件：[美術設計規格書.md](art/美術設計規格書.md)、[archive/美術設計規格書_v1_擬真介面.md](archive/美術設計規格書_v1_擬真介面.md)

## [2026-11-07] 待辦 | 規格書 v2 之後

- [ ] 決定遊戲調性與長文字字型，把對應的【未定】改掉
- [ ] 開始做正式的 `index.html` 灰盒版（照美術規格書第三章 Token 與第九章版面）
- [ ] 音效尚未在樣張實作
- [ ] 手機實機測試專注寫稿模式（鍵盤）

## [2026-11-25 00:21] rule | 導入結構化協作文件架構與開發技能工具鏈 | 全域
- **執行代理**：Antigravity by Google DeepMind
- **模型版本**：Gemini 4 Hydrogen
- **具體變更**：參照 Epoch-Kairos 專案架構，為本專案建立手機端指派與多 AI 接力協作架構：新增 `AGENTS.md`（核心規範、接手順序、日誌／問題／待辦格式與 Git 協定）、`DESIGN.md`（已定／暫定／待決／否決紀錄與版本歷程）、`docs/todo.md`（遷移既有待辦並拆解為 `TD-001` 至 `TD-009`）、`docs/issues.md` 與 `docs/issues/closed/`（登記 `FP-001` 追蹤 `docs/dev/實作規格書.md` 與像素 RPG v2 之規格落差）。改寫 `CLAUDE.md`、`docs/index.md`、`README.md` 與本檔檔頭索引。新增三個適配本專案單倉庫與尚未開工現況之專屬 Skill（`.agents/skills/` 正本與 `.claude/skills/` 轉介檔）：`git-sync-guardian`（移除雙倉庫、支援 `main` 與雲端功能分支、相容舊版日誌與 `FP-NNN`/`TD-NNN` 逐條暫存）、`project-audit`（`lint_project.py`、`issues_for.py`、`archive_issues.py`）與 `game-build-pipeline`（`pipeline_status.py`、`verify_app.js` 雙端瀏覽器檢查）。


## [2026-11-25 01:04] spec | 遊戲流程 v2 定案：選角色、裁決頁、前端計分與 10 則事件 | 全域
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：與使用者討論後定案遊戲流程 v2：開場自選 4 位角色、讀爆料不計時、寫稿起算 180 秒且送審等待時暫停、新增裁決頁、緊急撤回限 1 次並加「截圖已流出」懲罰、LLM 只判讀而由前端固定公式計分、離線關鍵字判讀、隱藏結局「被抓包 AI 代寫」、LLM 改用 Command Code Provider API（已實測 CORS 可由瀏覽器直接呼叫）。調性定為荒謬搞笑、長文字定為 Noto Sans TC、新聞卡一鍵下載加長按存圖、音效電腦預設開手機預設靜音。新增 `docs/dev/角色與事件庫.md`（4 位角色、10 則標準事件）；改寫 `docs/dev/實作規格書.md`（修正 `FP-001`）；更新提案、美術設計規格書、`DESIGN.md`、`AGENTS.md` 紅線（允許可選的 `worker/` 中繼程式）、`README.md`、`docs/index.md`、`pipeline_status.py` 檢核條件；新增 `.gitignore`。完成並刪除 `TD-001`、`TD-002`；更新 `TD-003` 至 `TD-009`；新增 `TD-010`（角色選擇）、`TD-011`（計分與離線判讀）、`TD-012`（Cloudflare Worker 中繼，使用者指示排入之後）。

## [2026-11-25 01:20] feat | index.html 第一版：可完整遊玩的灰盒版 | 全域
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：建立根目錄 `index.html`（單檔，沿用樣張 v3 元件 CSS 與點陣繪圖）：封面與最佳紀錄、`STATE_SELECT` 選角（4 位主角同骨架換配件）、依角色抽 10 則事件、180 秒計時（寫稿起算、送審暫停、裁決頁繼續倒數）、策略指令與道歉影片圖層、6 人設留言瀑布流與手機直播聊天室、`STATE_VERDICT` 裁決頁與 `STATE_REVISE` 撤回（限 1 次、截圖流出懲罰）、`offlineJudge()` 與 `scoreRound()` 前端計分、Command Code `callLLMJudge()`（未以真實 Key 實測）、五種結局像素新聞卡（一鍵下載）、名醫診斷書、Web Audio 音效、設定彈窗。以內建瀏覽器 iframe 於 1360／900／390 寬度與無頭 Chrome 截圖驗證：無 JS 錯誤、無橫向溢出、5 組測試稿結局符合預期；依實測下修計分係數並同步實作規格書。「知識型 YouTuber」改為「知識型影片創作者」以符合虛構品牌原則。完成並刪除 `TD-003`、`TD-004`、`TD-005`；`TD-006`、`TD-007`、`TD-010`、`TD-011` 補進度；登記 `FP-002`（Cubic 11 子集缺字）。

## [2026-11-25 09:34] config | 新增 GitHub Pages 發布流程（只發布 index.html） | #測試驗證
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：依使用者決定比照 Epoch-Kairos，新增 `.github/workflows/pages.yml`：`main` 上 `index.html` 或本流程檔變動時（或手動觸發）只把 `index.html` 打包上傳 GitHub Pages，文件、樣張與日後的 `worker/` 不上站，供手機實機測試（`TD-008`）。更新 `AGENTS.md` 架構樹與 `TD-009` 進度；待使用者將 Pages Source 設為 GitHub Actions。

## [2026-11-25 12:12] update | README 加入線上遊玩網址 | #測試驗證
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：使用者已將 Pages Source 設為 GitHub Actions 並完成首次部署，確認 <https://zhi816.github.io/firestorm-pr-180s/> 回應 200、頁面標題正確。`README.md` 開頭加入線上遊玩網址，進度清單拆出「GitHub Pages 部署」並勾選；更新 `TD-009` 進度（尚缺手機實機驗收與 Demo 影片）。

## [2026-11-25 12:30] feat | 角色專屬直播間與事件專屬指令（每則事件 4＋4） | #測試驗證
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：依使用者要求（兩組指令都依事件、各 4 個、全部專屬），移除 7 個通用 `TACTICS` 與 `tactic_overrides`，改為每則事件 4 個影片形式＋4 個公關話術，共 80 個；計分改由各指令的 `fx`（誠意、甩鍋、廠商信任、炎上、紅旗、need 一致性檢查）資料驅動，提示文字由 `fx` 自動產生，話術附專屬留言 `say`，兩組指令每局隨機排序。道歉影片背景改為四位角色各一間直播間（化妝間、電競房、書房、廚房），新增 30 餘種事件道具與全黑、關燈、變聲器雜訊等畫面效果；電腦版指令改為 2×2。同步更新角色與事件庫第二、三章、實作規格書第三章、美術設計規格書第六章、DESIGN.md、提案書、`TD-010`、`TD-011`。以無頭 Chrome 驗證：40 個影片形式畫面全數截圖檢查；4 位角色在電腦與手機寬度各跑完寫稿、裁決、撤回改寫、結局全流程，無 JS 錯誤、無橫向溢出，專屬留言正確出現。

## [2026-11-25 14:57] feat | 離線留言補齊每則事件 12 則並加入 2026 網路用語 | #測試驗證
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：依使用者同意，為 10 則事件各補 6 則離線留言（共 12 則，每位人設 2 則），離線模式每位人設每局隨機抽 1 則；新留言少量混入查詢所得之 2026 年台灣 Threads 用語（留友看、破防、硬控、質疑理解成為、ㄅ級分、ꉂ𐤔、很有觸），不使用已過時或與真實人物綁定的梗。System Prompt 新增一條：可適度用梗、每次最多兩則。同步更新角色與事件庫、實作規格書第五章與 `TD-011` 進度。以無頭 Chrome 重跑 4 位角色電腦與手機全流程，無 JS 錯誤，結局與先前一致。

## [2026-11-25 15:10] fix | 手機公審留言放寬行數並可點開完整留言列表 | #手機版
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：使用者以 iPhone 實機回報手機公審畫面的直播聊天室留言每則只顯示 1 行、內容被截斷（與 `TD-008` 手機實測相關）。依使用者選擇，`index.html` 手機版聊天室改為全寬、最多 2 則、每則最多 3 行；影片右上角新增「全部留言 N ▸」按鈕，點按鈕或點留言即從下方滑出完整留言列表（沿用 `#feedPn`，含讚數與扣粉數，可捲動，「關閉」鈕或 `Esc` 關閉，切換分頁時自動收起）；電腦版不受影響。同步更新 DESIGN.md 第三章第 2 項。以無頭 Chrome 390 寬實測公審畫面與列表展開，無 JS 錯誤、無橫向捲軸；`lint_project.py` ERROR 0。

## [2026-11-25 15:13] fix | 手機點輸入框不再自動放大畫面 | #手機版
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：使用者回報 iPhone 點聲明稿輸入框時畫面突然放大。原因是 iOS Safari 對字級小於 16px 的輸入欄位聚焦時自動縮放（聲明稿 15px、設定彈窗 12px）。`index.html` 手機版（<=760px）將 `textarea`、`input`、`select` 統一設為 16px，電腦版不變；專注寫稿模式（隱藏指令區、保留影片字幕預覽）維持原設計。以無頭 Chrome 量測計算後字級：390 寬三者皆 16px，1360 寬維持 15px／12px。與 `TD-008` 手機實測相關。

## [2026-11-25 15:22] feat | 新增 Web Audio 背景音樂（搞笑曲與寫稿緊張曲） | #音效
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：依使用者要求，`index.html` 新增 `Music` 模組，以 Web Audio 即時合成兩首 4 小節循環 8-bit 曲（無音檔、提前排程避免卡頓）：`fun` 搞笑輕快曲用於封面、選角、爆料、公審、裁決與結局；`tense` 緊張曲用於寫稿與撤回改稿，剩 30 秒加速 18%、最後 10 秒音量降至 45% 讓位給心跳聲。依狀態機自動切換，與音效共用開關（按鈕改名「聲音」、設定改為「開啟背景音樂與音效」），手機預設靜音維持不變，切到背景分頁時自動暫停。同步更新 DESIGN.md 第四章第 3 項。以無頭 Chrome 跑完選角、爆料、寫稿、剩 25 秒、靜音與恢復、公審，曲目切換正確且無 JS 錯誤；實際聽感待使用者試聽。與 `TD-007` 音效相關。

## [2026-11-25 15:28] feat | 手機滿版 App 模式（加入主畫面與全螢幕） | #手機版
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：使用者希望手機開啟時更像 App、不要瀏覽器工具列。因 iOS Safari 不允許網頁隱藏網址列，`index.html` 改走「加入主畫面」：新增 `apple-mobile-web-app-capable`、`black-translucent` 狀態列等設定，執行時以 canvas 畫火焰圖示（180、192、512）並以 data URL 產生 manifest（`display: standalone`，維持單檔部署）；封面與選角頁頂底加入安全區域邊距，關閉下拉回彈與雙擊縮放。手機封面首次顯示可關閉的教學提示（記於 `localStorage`），iOS 教「分享 → 加入主畫面」，Android 等支援 Fullscreen API 的瀏覽器按「開始挑戰」自動切全螢幕。同步更新 DESIGN.md 第三章第 2 項。以無頭 Chrome（iPhone UA、390 寬）確認提示、圖示與 manifest 正確產生且無 JS 錯誤；主畫面圖示與全螢幕實際效果待使用者實機確認。

## [2026-11-25 15:32] fix | 重做 Cubic 11 子集修正新聞卡混用字型 | #UI介面
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：修正 `FP-002`。經使用者同意自官方倉庫取得 Cubic 11 完整字型（不進版控），新增 `.agents/skills/game-build-pipeline/scripts/font_subset.py`，以 `index.html` 實際用字重做內嵌子集（664 字增為 1288 字，woff2 約 53KB，`index.html` 約增加 32KB）；依使用者選擇只嵌用到的字。以內建瀏覽器實測頁面 1144 個中文字全部由 Cubic 11 繪製，新聞卡與診斷書不再混用字型，`verify_app.js` 桌面與手機 FAIL 0。game-build-pipeline S3 新增缺字檢查步驟，美術設計規格書第四章補充子集產生方式，`TD-007` 進度移除缺字項。

## [2026-11-25 15:31] config | Pages 發布拆成打包與發布兩個工作並加失敗重試 | #測試驗證
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：使用者看到 GitHub 提交列表出現紅叉。查證三次失敗（f77d46c、4411a3c、31a9e10）都是 `deploy-pages` 回報「No artifacts named github-pages」，但該次執行的成品其實已上傳（API 查得到），同一設定另有三次成功，判定是同一工作內成品尚未登錄完成的時間差；推送本身正常。因 31a9e10 發布失敗，線上版停在 5592e57，缺背景音樂與手機 App 模式。`.github/workflows/pages.yml` 改為 `build`（打包上傳）與 `deploy`（`needs: build`）兩個工作，發布失敗時等待 30 秒重試一次；本次修改流程檔即觸發重新發布，補上前述兩項功能。與 `TD-009` 部署相關。

## [2026-11-25 15:32] feat | Cloudflare Worker 中繼伺服器程式完成，前端改為優先走公用 AI 線路 | #LLM串接
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：`TD-012` 程式部分完成。使用者已自行在 Cloudflare 以 Hello World 範本建立 Worker `firestorm-relay`。新增 `worker/`：`src/index.js`（`GET /health`、`POST /judge`；驗證角色、事件、策略與 500 字上限；由 Worker 組裝 Prompt、鎖定模型與 `max_tokens`；回應只回傳判讀 JSON 白名單欄位；SQLite 版 Durable Object 限流，每 IP 每小時 30 次、全站每日 300 次可由後台變數調整，IP 只存雜湊；只接受 GitHub Pages 與本機來源；日誌不記聲明稿）、`build.mjs`（從 `index.html` 原樣抽出 `SYSTEM_PROMPT`、`userPrompt()` 與角色／事件／策略資料產生 `src/prompt-data.js`，部署前自動執行）、`wrangler.toml`。前端 `index.html` 新增 `RELAY_URL`、開場探測、送審順序公用線路 → 玩家 Key → 離線、429 後暫停 10 分鐘，並更新設定彈窗與封面說明文字；這部分修改因另一工作階段同時提交 `index.html`，已隨提交 `31a9e10` 推送。新增 [中繼伺服器部署說明.md](dev/中繼伺服器部署說明.md)，改寫實作規格書第一、七、九章，同步 `AGENTS.md`、`README.md`、`docs/index.md`。以 Node 模擬 Worker 執行環境跑 42 項測試、以無頭 Chrome 跑前端加 Worker 端到端 16 項（正常判讀、撤回附上次敗筆、超過上限、未設金鑰、Worker 無回應、上游逾時、`verify_app.js` 雙端），全數通過。尚待使用者部署程式碼並設定金鑰 Secret 後實測。

## [2026-11-25 15:35] fix | 亂碼聲明稿比照空白判神隱 | #狀態機
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：使用者盤點 AI 用途並與提案對照後，要求補上提案「空白或亂碼判神隱」中缺少的亂碼判定。`index.html` 新增 `isGibberish()`（規則寫入 [實作規格書.md](dev/實作規格書.md) 第二章規則 3）：只有符號、數字或注音、注音文、同字或同一小段重複、英文鍵盤亂按，送出時比照空白判神隱，不送 AI、不能撤回，炎上度 100、結局身敗名裂。敗筆依倒數歸零、空白、亂碼分別顯示（原本空白送出也顯示「時間到了」），亂碼另加 6 位人設專屬留言；玩法說明改為「時間到、空白或亂碼送出」。同一回合另行提交待辦 `TD-013`（網民大軍與公關裁判長拆成兩個 AI）與 `TD-014`（裁判先挑錯再打分）。以無頭 Chrome 驗證：26 組亂碼與非亂碼單元測試（含官腔小幫手原稿、中英混合與注音梗「ㄏㄏ」不誤判）、亂碼／空白／倒數歸零／正常稿四種送出流程、`verify_app.js` 雙端 FAIL 0、全程無 JS 錯誤。

## [2026-11-25 15:40] fix | 背景音樂與音效改為手機也預設開啟 | #音效
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：使用者改定預設音樂要開啟。`index.html` 未存過設定的玩家，電腦與手機皆預設開啟背景音樂與音效（瀏覽器限制下於首次點擊時開始播放），已手動切換過的玩家維持其選擇。同步更新 DESIGN.md 第四章第 3 項、美術設計規格書第十一章預設狀態與 `TD-007` 進度描述，取代原「手機版預設靜音」決定。

## [2026-11-25 15:42] rule | 提交日誌一律加 --log-heading 指定自己的標題 | 全域
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：依使用者同意新增規則。起因：提交 79de79a 時，`safe_commit_push.py` 只以 `--agent "Claude Code"` 挑日誌條目，把另一個同名 Claude Code 對話剛寫的 Pages 日誌一起提交。`AGENTS.md` 第七章第 3 項、`CLAUDE.md` 每日鐵律與 git-sync-guardian 之 SKILL.md（核心鐵律、指令範例、旗標說明）改為：提交 `docs/log.md` 時一律加 `--log-heading` 填自己剛寫的標題整行，只提交這幾筆。腳本本身未改（該參數原已存在）。

## [2026-11-25 15:46] design | 四間直播間補光燈改為各自不同造型 | #像素美術
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：使用者反映每個直播間背景都有同一個圈圈、看不出是什麼。查證是 `index.html` 的 `ringLight()` 在四間直播間都畫同一個置中空心環形補光燈，沒有支架，像主角頭上的光環。依使用者要求「每個補光燈設計都不同」，改為 `LAMPS` 四種造型並新增 `beam()` 半透明光束：小艾為粉色外殼環形燈（暖白 LED 燈珠、U 形支架）、阿凱為電競椅兩側七彩 RGB 燈棒、博士 Leo 為左側柔光箱與三腳架、饅頭為右側紅色燈罩彎管夾燈斜照桌面；中途試過的直立柔光傘與正面柔光傘因看起來像吊燈與電風扇而捨棄。全部畫在 `x 28～100` 以內，以無頭 Chrome 截圖確認手機公審正方形裁切仍完整可見；`verify_app.js` 桌面與手機 FAIL 0，`lint_project.py` ERROR 0。同步改寫 [DESIGN.md](../DESIGN.md) 第二章第 2 點與 [美術設計規格書.md](art/美術設計規格書.md) 第六章圖層表與角色直播間表。另：本工作進行中，提交 `7be849b`（音效預設開啟）連同整份 `index.html` 帶入了本項半成品，本次提交為定稿。

## [2026-11-25 15:57] update | 中繼伺服器部署說明改為實際後台名稱，Worker 已連結 GitHub 自動部署 | #文件
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：使用者依指示在 Cloudflare 將 Worker `firestorm-relay` 以 Workers Builds 連結 GitHub（Path `/worker`、取消 Preview builds）。依實際後台畫面改寫 [中繼伺服器部署說明.md](dev/中繼伺服器部署說明.md)：根目錄設定位於 Advanced settings 的 Path；建置區的 Variables and secrets 不可放金鑰，金鑰改放 Settings 最上方的 Runtime variables and secrets；Bindings 不用手動新增；連結後要等下一次推送才會首次建置。同步更新 `TD-012` 進度。本次推送即用來觸發首次自動部署。

## [2026-11-25 16:05] test | Worker 中繼伺服器上線實測通過，TD-012 結案 | #LLM串接
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：使用者推送觸發 Workers Builds 首次自動部署成功（約 1 分鐘），Durable Object `LIMITER` 隨部署自動建立；使用者於 Runtime variables and secrets 設定 Secret `COMMAND_CODE_API_KEY` 後，`/health` 回 `"ready":true`。線上實測：來源 `zhi816.github.io` 預檢放行、其他來源 403；以小艾 EVENT_01 誠懇稿送 1 次真實判讀，預設模型約 6.2 秒回傳合法 JSON（三題皆回應、誠意 88、6 則留言與標題齊全，回應不含金鑰）；使用者以手機實玩一局確認可用，免輸入 Key，玩家自備 Key 仍保留為備選。完成並刪除 `TD-012`；實測結果寫入 `TD-006` 進度、實作規格書第七、九章、部署說明第一章與 README 進度。

## [2026-11-25 16:07] design | 影片形式道具全面融合進影片畫面 | #像素美術
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：依使用者要求檢查所有影片形式是否融合進影片。以實際 `renderVideo()` 畫出 10 則事件 40 個影片形式在可遇到角色下的全部 68 種組合並逐張檢查，修正 `index.html`：（1）手機正方形裁切看不到的道具移進 `x 28～100`：四位前任、香爐（新增頌缽）、T 恤堆、論文堆、手機陣、坐在桌上的貓、抽獎箱、冰箱、吊掛 T 恤、重播畫面、視訊螢幕、假收據；（2）指令寫抱著／拿著／舉著卻浮在旁邊的道具改為拿在主角胸前並露出雙手：新增 `cat_hold`（抱著貓鞠躬改用）、狗狗照片、結業證書、手寫道歉看板；（3）T 恤堆改為疊在桌面上；穿著那件 T 恤加黑框與 Logo，小艾白衣上也看得出來；（4）背景換成名校照片改為整片校園虛擬背景（藍天、紅磚樓、白柱、鐘樓、草地）；（5）補光燈改由 `ROOM_LAMP` 指定，畫在背景類道具之後，鐵門、店門口、名校照片三種整片換景加 `scene` 旗標時不畫燈；（6）關燈形式（關燈只留一盞小燈、關掉 RGB 燈跪坐道歉）改為 `nightLight()`：補光燈與 RGB 燈棒切成關燈狀態，桌上加一盞小檯燈從右下照亮主角，取代原本的暗色遮罩加硬邊方塊。`verify_app.js` 桌面與手機 FAIL 0，`lint_project.py` ERROR 0。同步 [DESIGN.md](../DESIGN.md) 第二章第 2 點與 [美術設計規格書.md](art/美術設計規格書.md) 第六章圖層表與擺放原則。

## [2026-11-25 16:22] feat | 網民大軍與公關裁判長拆成兩個 AI 依序呼叫，裁判改為先挑錯再打分 | #LLM串接
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：`TD-013`、`TD-014` 程式與文件完成（於分支 `claude/td-013-split-ai` 實作後併入 main，避免與同時修改 `index.html` 的其他工作階段互相覆蓋）。依使用者決定網民先、裁判後：`index.html` 新增 PROMPT 區塊，網民大軍 Prompt 為 6 位人設各定固定招式（柯南點具體細節、黑粉結尾接動作、死忠粉越護越黑、廠商爆虛構內幕、八卦客預告標題黨、迷因把最糟的一句改成梗），至少 3 則以「」引用聲明稿原句；公關裁判長改為「炎上急診室」毒舌主治醫師，JSON 欄位順序改為先逐題判讀、敗筆（引用原句再戳破）、紅旗、病名、醫囑、標題，最後才打誠意與甩鍋並附評分錨點，可引用網友留言但評分只看聲明稿。送審依序呼叫兩位 AI，各自失敗只退回該部分（網民失敗用離線留言、裁判失敗用離線判讀），網民 temperature 0.9、裁判 0.7。Worker 拆成 `/crowd`、`/judge`，預設上限加倍為每 IP 每小時 60 次、全站每日 600 次；`build.mjs` 改為抽出 PROMPT 區塊並先試跑。改寫實作規格書第四章第 2、5、6 節與第七章、部署說明。Worker 模擬 30 項、無頭 Chrome 端到端 19 項（含兩邊各自失敗、撤回、限流、玩家自備 Key、前端與 Worker 組出的 Prompt 一字不差、`verify_app.js` 雙端）全過；`lint_project.py` ERROR 0。尚待部署後實測總等待時間。

## [2026-11-25 16:24] feat | 手機版裁決頁下方直接內嵌 YouTube 式完整留言區 | #手機版
- **執行代理**：Antigravity by Google DeepMind
- **模型版本**：Gemini 4 Hydrogen
- **具體變更**：依使用者實機截圖與需求（「結算／裁決頁看不到留言，希望像 YouTube 一樣在下方直接看到全部網民留言」），調整 `index.html`：（1）手機版（`<=760px`）進入裁決頁 `data-view="verdict"` 時直接顯示 `#feedPn`（「炎串 · 留言區」與全部 6 則留言卡片 `.cm`）於 `#verdictPn` 下方，取消高度上限與內部捲軸改隨頁面自然往下捲動，並加上 `overflow-x: hidden` 避免滑入動畫造成橫向溢出；（2）隱藏空白時的 `#apiNote`（`min-height: 0; margin-top: 0; :empty { display: none }`），消除裁決面板與留言區之間多餘空隙；（3）移除冗餘之 `#toFeed`（「看留言」）按鈕，使裁決頁維持「緊急撤回」與「認了，看結局」兩顆主按鈕，也讓「炎串 · 留言區」標題與首則留言於 390×844 螢幕初見即可露出一角提示可往下捲動（同時修正電腦版點擊「看留言」會切離裁決頁且無鈕可返回的問題）。同步更新 [DESIGN.md](../DESIGN.md) 第三章第 2 項、[美術設計規格書.md](art/美術設計規格書.md) 第九章第 2 節與 [實作規格書.md](dev/實作規格書.md) 第六章。以無頭 Chrome 驗證：`verify_app.js` 桌面（1360×900）與手機（390×844）皆 `FAIL 0, WARN 0`；手機端實跑寫稿→公審→裁決頁（6 則留言皆完整顯示、橫向溢出 0px）→撤回改寫→結局全流程通過且畫面截圖確認無誤。


## [2026-11-25 17:20] feat | 網民與裁判改為雙模型分工並支援 reasoning_effort 自動控制 | #LLM串接
- **執行代理**：Antigravity by Google DeepMind
- **模型版本**：Gemini 4 Hydrogen
- **具體變更**：依使用者拍板，針對 `TD-013` 拆分後 `deepseek/deepseek-v4.1-flash-fast` 預設長推理耗盡 2000 token 的問題，於 `worker/src/index.js` 與 `index.html` 實作雙模型分工與低延遲推理檔位控制：（1）預設改為網民 `Qwen/Qwen3.7-Flash`、裁判 `xiaomi/mimo-v2.6-flash`（皆為 Command Code 目錄之 `individual-go` 低價非強制推理模型），設定頁下拉選單預設為 `auto`（自動分工）並保留 7 個候選單一模型；（2）建立 `MODEL_EFFORT` 對照表，僅對支援且須壓低思考的模型帶入 `reasoning_effort`（DeepSeek V4.1 / Hy4 設 `"off"`、Qwen3.8 / GLM-5.3 設 `"low"`），非推理模型不帶該欄以避免上游報錯；（3）Worker 新增 `CROWD_MODEL`、`JUDGE_MODEL`、`CROWD_REASONING_EFFORT`、`JUDGE_REASONING_EFFORT`、`REASONING_EFFORT` 環境變數支援，於 `diag` 與紀錄補上實際模型與檔位，並將 `UPSTREAM_TIMEOUT_MS` 由暫時量測值 45000ms 還原為 11000ms。同步更新 [實作規格書.md](dev/實作規格書.md)、[中繼伺服器部署說明.md](dev/中繼伺服器部署說明.md) 與 [todo.md](todo.md) 之 `TD-013` 進度（待 Worker 部署後實測線上耗時）。驗證：`node worker/build.mjs --check` 同步；Worker 模擬 5 項雙模型與覆蓋案例全過；無頭 Chrome 執行 `verify_app.js` 桌面（1360×900）與手機（390×844）皆 `FAIL 0, WARN 0`，設定頁與 `callLLM` 模擬送出參數正確；`lint_project.py` ERROR 0。


## [2026-11-25 18:50] feat | 實測驗證 deepseek-off 雙端 2.6 秒，公審頁改為網民先播＋下方留言區＋背景裁判按鈕跳轉 | #LLM串接
- **執行代理**：Antigravity by Google DeepMind
- **模型版本**：Gemini 4 Hydrogen
- **具體變更**：完成 `TD-013`、`TD-014`、`TD-016`。（1）實測線上 Worker 各候選模型：`Qwen/Qwen3.7-Flash` `/crowd` 超過 30 秒逾時、`tencent/hy4-flash`（`"off"`）`/crowd` 5.31 秒回非 JSON、`xiaomi/mimo-v2.6-flash` `/judge` 20.25 秒成功（172 reasoning tokens）、`deepseek/deepseek-v4.1-flash-fast`（`reasoning_effort: "off"`）`/crowd` 2.69 秒、`/judge` 2.59 秒（皆為 0 reasoning tokens 且 JSON 與笑果俱佳），故將兩位預設改回 `deepseek/deepseek-v4.1-flash-fast`（`"off"`）並保留各自覆蓋變數，Worker 逾時定為網民 12 秒／裁判 24 秒（前端 13 秒／25 秒）；（2）依使用者提案調整 `index.html` 公審流程：送審先呼叫網民大軍，一拿到留言即開播公審動畫並於手機版對話框下方直接顯示完整「炎串 · 留言區」（`STATE_AUDITING` 亦適用 `.stage { display: contents }` 與 `order` 排序），同時在背景並行呼叫裁判長；裁判完成後啟用【查看裁判長判決 ▶】按鈕由玩家主動跳轉（提前點擊時自動補齊剩餘留言）；（3）同步更新 [實作規格書.md](dev/實作規格書.md)、[中繼伺服器部署說明.md](dev/中繼伺服器部署說明.md)、[美術設計規格書.md](art/美術設計規格書.md) 與 [DESIGN.md](../DESIGN.md)，並刪除 `docs/todo.md` 已完成之 `TD-013`、`TD-014`、`TD-016`。驗證：Worker 模擬 3 項、無頭 Chrome `verify_app.js` 桌面（1360×900）與手機（390×844）`FAIL 0, WARN 0`、手機版延遲背景裁判與撤回斷網端到端測試全過；`lint_project.py` ERROR 0。


## [2026-11-25 19:03] fix | 手機版裁決頁將判決提示對話框置於最上方（裁判面板與留言區之上） | #手機版
- **執行代理**：Antigravity by Google DeepMind
- **模型版本**：Gemini 4 Hydrogen
- **具體變更**：依使用者手機實機截圖回饋，調整 `index.html` 手機版（`<=760px`）`data-view="verdict"` 版面順序：透過 `.stage { display: contents }` 與 `order` 排序，將 `#dlg`（「裁判長宣讀判決！倒數繼續跑，要認了，還是【緊急撤回】？」）置頂於 `#verdictPn`（裁判長判決面板）上方，`#feedPn`（炎串 · 留言區）維持在最下方，避免長留言區把判決提示推到頁尾。同步更新 [DESIGN.md](../DESIGN.md) 第三章第 2 項與 [美術設計規格書.md](art/美術設計規格書.md) 第九章第 2 節。驗證：無頭 Chrome `verify_app.js` 桌面（1360×900）與手機（390×844）`FAIL 0, WARN 0`，手機 `STATE_VERDICT` 元素座標依序為 `#dlg`（72px）→ `#verdictPn`（176px）→ `#feedPn`（710.8px）且橫向溢出 `0px`；`lint_project.py` ERROR 0。

## [2026-11-27 12:43] update | 封存電腦版排版現況截圖並建立 TD-017 待辦 | #UI介面
- **執行代理**：Antigravity by Google DeepMind
- **模型版本**：Gemini 4 Hydrogen
- **具體變更**：依使用者提供的電腦寬螢幕實機截圖，將兩張現況截圖存檔至 [桌面版排版截圖_開場.jpg](assets/桌面版排版截圖_開場.jpg) 與 [桌面版排版截圖_裁決.jpg](assets/桌面版排版截圖_裁決.jpg)，同步收錄於 [index.md](index.md)，並於 [todo.md](todo.md) 新增 `TD-017`（優化電腦寬螢幕三欄排版與畫面空間配置，暫不改動 `index.html`）。

## [2026-11-27 22:19] feat | 優化電腦寬螢幕滿版三欄排版與中欄並排配置（TD-017） | #UI介面
- **執行代理**：Antigravity by Google DeepMind
- **模型版本**：Gemini 4 Hydrogen
- **具體變更**：完成 `TD-017` 並刪除 [todo.md](todo.md) 對應條目。依使用者確認方案調整 [index.html](../index.html) 桌面版（`>1080px`）版面：（1）`.wrap` 與 `.res-in` 改為 `max-width: 96vw` 滿版延展，三欄採彈性比例（`1081~1279px` 為 `23:50:27`，`>=1280px` 為 `21:54:25`）；（2）`>=1280px` 在 `draft` 與 `verdict` 階段中欄改為左（`0.88fr` 道歉影片）右（`1.12fr` 指令聲明稿／裁判長判決）並排對齊頂部、微調按鈕字級與 `1280~1539px` 隱藏 `.long-lbl` 避免折行，並限制結局 `#newsImg` 最大高度；（3）`1081~1279px` 裁決頁將 `#verdictPn` 置頂於影片上方，`showVerdict()` 改用 `scrollIntoView({block:"nearest"})`；（4）`.feed` 採 `clamp(360px, calc(100vh - 300px), 660px)` 限高捲動，桌面版未開播（`:empty`）顯示等待提示。同步更新 [DESIGN.md](../DESIGN.md) 第三章與 [美術設計規格書.md](art/美術設計規格書.md) 第九章。驗證：本機瀏覽器代理於 `1920×950`（`crisis` / `draft` / `verdict` / `result` 皆 `<=950px` 一屏看完）、`1360×900` 與手機 `390×844` 執行對等檢查皆 0 錯誤、0 橫向溢出、0 元件裁切；`lint_project.py` ERROR 0、`pipeline_status.py` 全數 OK、`node worker/build.mjs --check` 同步。

## [2026-11-27 22:41] feat | 將 RPG 對話框改為頂部浮動自動消失提示窗並修正重複文案 | #UI介面
- **執行代理**：Antigravity by Google DeepMind
- **模型版本**：Gemini 4 Hydrogen
- **具體變更**：依使用者回饋將 [index.html](../index.html) 底部對話框 `#dlg` 改為頂部浮動自動消失 RPG 提示窗（`position: fixed`，桌面版懸浮頂部中央 `top: 16px`、手機版懸浮頂部 `#hud` 下方並保留頭像與打字專注自動隱藏），不佔靜態版面高度、約 2.6～4.5 秒自動淡出且可點擊關閉（切換至封面／選角／說明／結局時自動清除）；將公審結束提示由「點下方按鈕看結果」改為「網友公審結束，裁判長判決已出爐！」，消除與 `#auditAct` 按鈕的重複與方向錯誤。同步更新 [DESIGN.md](../DESIGN.md) 第二、三章與 [美術設計規格書.md](art/美術設計規格書.md) 第五、九章。驗證：瀏覽器代理實測 `1360×900`（`crisis` 884.88px、`draft`/`audit`/`verdict` 皆 812.88px <= 900px）、`1920×950` 與手機 `390×844` 全數 0 錯誤、0 橫向溢出，頂部懸浮定位、開戰／公審／裁決自動淡出與打字隱藏皆正常；`lint_project.py` ERROR 0、`pipeline_status.py` 全數 OK、`node worker/build.mjs --check` 同步。

## [2026-11-27 22:43] feat | 將「接招！開始寫聲明」按鈕移至中欄道歉影片正下方 | #UI介面
- **執行代理**：Antigravity by Google DeepMind
- **模型版本**：Gemini 4 Hydrogen
- **具體變更**：依使用者回饋將 [index.html](../index.html) 的 `#crisisCta`（「接招！開始寫聲明」）由 `.col.left` 移至 `.col.center`（`.monitor` 正下方），於 `>=1280px` 套用 `max-width: 780px; width: 100%; justify-self: center` 與道歉影片對齊且單行顯示，改善左欄過擠與折行；手機版（`<=760px`）透過 `.left` / `.center` 皆為 `display: contents` 維持既有順序不變。同步更新 [美術設計規格書.md](art/美術設計規格書.md) 第九章。驗證：瀏覽器代理實測 `1360×900`（`812.88px` 高）、`1920×950`（`790.78px` 高）與手機 `390×844` 皆 0 錯誤、0 橫向溢出，且 `#crisisCta` 單行對齊 `.monitor` 下方並可正常進入寫稿頁；`lint_project.py` ERROR 0、`pipeline_status.py` 全數 OK、`node worker/build.mjs --check` 同步。

## [2026-11-27 22:47] feat | 開場與寫稿階段隱藏空白留言欄以放大主視覺道歉影片 | #UI介面
- **執行代理**：Antigravity by Google DeepMind
- **模型版本**：Gemini 4 Hydrogen
- **具體變更**：依使用者回饋調整 [index.html](../index.html) 桌面版（`>1080px`）空間分配：在尚未開播無留言的 `crisis` 與 `draft` 階段隱藏右欄 `#feedPn`，改採兩欄配置（`>=1280px` 為 `21fr : 79fr`、`1081~1279px` 為 `22fr : 78fr`），將原右欄空白空間全數釋放給主視覺道歉影片——`>=1280px` `crisis` 影片與 `#crisisCta` 放大至 `920px`、`draft` 中欄採 `1.15fr : 1fr` 並排大影片與 `#cmdPn`；進入 `audit` 與 `verdict` 後展開三欄（`20fr : 56fr : 24fr`），裁決頁採 `0.95fr : 1.05fr` 並排。同步更新 [DESIGN.md](../DESIGN.md) 第三章與 [美術設計規格書.md](art/美術設計規格書.md) 第九章。驗證：瀏覽器代理實測 `1920×950`（`draft` `.monitor` 由 `421px` 放大至 `759.70px`、`crisis` 放大至 `920px`，各階段皆 `<=863.44px` 高）、`1360×900`（`draft` `.monitor` 由 `293px` 放大至 `532.53px`，各階段皆 `<=839.19px` 高）與手機 `390×844` 全數 0 錯誤、0 橫向溢出；`lint_project.py` ERROR 0、`pipeline_status.py` 全數 OK、`node worker/build.mjs --check` 同步。

## [2026-11-28 16:52] feat | AI 預設模型暫時改走 Command Code 免費模型 | #AI串接
- **執行代理**：Claude Code by Anthropic
- **模型版本**：Claude Opus 5.5
- **具體變更**：Command Code GOAT 月度額度已用 98%（12-11 重置），依使用者指示把兩位 AI 的預設模型暫時改成免費模型（各每天 1000 次、不扣 GOAT 額度）：網民大軍 `glyph-cluster:free`、公關裁判長 `flint-v1.0:free`。修改 [index.html](../index.html) 的 `DEFAULT_MODELS` 與玩家自備 Key 的模型選單（新增兩個免費模型，原有 DeepSeek 等模型保留可選），以及 [worker/src/index.js](../worker/src/index.js) 的 `KINDS` 預設模型；Cloudflare 後台的 `CROWD_MODEL`／`JUDGE_MODEL`／`MODEL` 變數仍可覆蓋。額度重置後可改回 `deepseek/deepseek-v4.1-flash-fast`。驗證：`cmd -p` 實測兩個免費模型皆可回覆；`node worker/build.mjs --check` 同步；公用線路實測結果見下一筆日誌。

## [2026-11-28 16:54] fix | 免費模型改用 Provider API 的完整模型 ID | #AI串接
- **執行代理**：Claude Code by Anthropic
- **模型版本**：Claude Opus 5.5
- **具體變更**：上一筆部署後公用線路實測兩位 AI 皆回 `upstream_http`（502）：Provider API 的模型 ID 需帶廠商前綴，CLI 名稱不能直接用。依 `https://api.commandcode.ai/provider/v1/models` 線上清單改為 `stealth/glyph-cluster:free`（網民大軍）與 `recursive/flint-v1.0:free`（公關裁判長），同步修改 [index.html](../index.html) 與 [worker/src/index.js](../worker/src/index.js)。驗證：`node worker/build.mjs --check` 同步；公用線路實測見下一筆日誌。

## [2026-11-28 17:05] fix | 免費模型實測過慢，AI 預設模型改回 DeepSeek | #AI串接
- **執行代理**：Claude Code by Anthropic
- **模型版本**：Claude Opus 5.5
- **具體變更**：上一筆部署後公用線路實測 3 局，網民與裁判全數 `upstream_timeout`（504，分別卡滿 12 秒與 24 秒）。以 `cmd -p` 送入真實 Prompt 計時：網民用 `stealth/glyph-cluster:free` 推理 low 64 秒、medium 84 秒；裁判用 `recursive/flint-v1.0:free`（推理強度不可調）189 秒、改用 glyph 46 秒；輸出內容與 JSON 格式皆正常，但遠超逾時。因此把 [index.html](../index.html) 的 `DEFAULT_MODELS` 與 [worker/src/index.js](../worker/src/index.js) 的 `KINDS` 改回 `deepseek/deepseek-v4.1-flash-fast`；兩個免費模型保留在玩家自備 Key 的模型選單，`MODEL_EFFORT` 為 glyph 設 `low`。驗證：`node worker/build.mjs --check` 同步；部署後公用線路實測結果見本筆提交後的回報。

## [2026-12-01 19:13] lint | 相容日誌歷史標籤 #AI串接 並維持新條目統一使用 #LLM串接 | #文件
- **執行代理**：Gemini Web by Google DeepMind
- **模型版本**：Gemini Web
- **具體變更**：遵循 `docs/log.md` 嚴格 append-only 原則（不回溯修改 2026-11-28 已提交之 3 筆日誌條目），於 [lint_project.py](../.agents/skills/project-audit/scripts/lint_project.py) 新增 `LEGACY_LOG_TAGS = {'#AI串接'}` 相容既有歷史條目，並於 [AGENTS.md](../AGENTS.md) 第六章第 2 節補充說明新條目仍統一使用 `#LLM串接`。執行 `lint_project.py` 確認恢復 `ERROR 0`。

## [2026-12-16 00:52] design | 介面 v2：電腦版像素作業系統視窗與手機 App 版面，重整操作流程與動畫 | #UI介面
- **執行代理**：Claude Code by Anthropic
- **模型版本**：Claude Opus 5.5
- **具體變更**：依使用者要求重整 [index.html](../index.html) 介面（遊戲資料、計分、AI 串接與繪圖邏輯不變）。電腦版（寬 >= 1024 且高 >= 600）改為虛構像素作業系統：「炎上大作戰.exe」視窗固定 1280×760 並以 CSS `zoom` 等比縮放，含可用的最小化／最大化／關閉、選單列、狀態列提示、工作列（開始選單、工作按鈕倒數、時鐘）與 3 個桌面彩蛋圖示；視窗內為 HUD（角色、三條數值、四步進度、倒數狀態）＋依階段切換的格線，主要按鈕固定在右下行動區；寫稿頁必答題常駐在聲明稿旁。手機改為 App 版面：底部固定行動按鈕＋四步進度分頁，寫稿順序為預覽、必答題、聲明稿、指令，打字時發布鈕跟在輸入框下方。新增回看模式、說明與設定對話框（開啟時暫停倒數）、少於 20 字或空白發布前確認、小幫手覆蓋前確認、Ctrl / Cmd + Enter 發布、封面直播預覽、抽事件輪盤、逐題蓋章、結局印章、扣粉飄字。設計原則參照 Anthropic 官方 `frontend-design` Skill（只讀取比對，未安裝）。同步更新 [AGENTS.md](../AGENTS.md) 紅線第 6 條、[DESIGN.md](../DESIGN.md) 第三章與否決紀錄、[美術設計規格書.md](art/美術設計規格書.md) 第五、九章、[實作規格書.md](dev/實作規格書.md) 第六章、[game-build-pipeline](../.agents/skills/game-build-pipeline/SKILL.md) 與 [README.md](../README.md)。驗證：瀏覽器實測電腦 1440×860 與手機 375×812 全流程（含撤回、回看、視窗按鈕、開始選單、對話框）；7 種尺寸（1024×640、1280×720、1360×900、1920×1080、390×844、768×1024、844×390）無執行錯誤、無橫向溢出、互動元件不出界；以瀏覽器量測內嵌 Cubic 11 子集，畫面上像素字型文字無缺字；`lint_project.py` ERROR 0。另：實測時公用 AI 線路兩支請求皆回 502，遊戲自動改走離線判讀，與本次改版無關。

## [2026-12-16 17:41] feat | 公用 AI 線路支援 Google Gemini 金鑰並回報上游狀態碼（FP-003） | #LLM串接
- **執行代理**：Claude Code by Anthropic
- **模型版本**：未標註（Claude Code 執行環境規定不得將模型識別碼寫入倉庫）
- **具體變更**：使用者表示 Command Code 已改為不含 Provider API 的入門方案，決定改用 Google AI Studio 金鑰（以 Google AI Pro 每月 Google Cloud 額度支付），選便宜模型、低思考。於分支 `claude/gemini-relay`（未合併 main）修改：（1）[worker/src/index.js](../worker/src/index.js) 新增 `PROVIDERS`／`resolveProvider()`，後台有 Secret `GEMINI_API_KEY` 時改走 `https://generativelanguage.googleapis.com/v1beta/openai/chat/completions`，預設模型 `gemini-3.1-flash-lite`、`reasoning_effort` 為 `minimal`（Gemini 3 系列無法完全關閉思考，此為最低檔）；未設定時沿用 Command Code，舊設定不受影響；`/health` 多回 `provider`，上游失敗時 502 回應與紀錄附 `upstream_status`（只有狀態碼，不含上游內容），方便分辨金鑰、方案或額度問題；（2）[index.html](../index.html) 設定頁的玩家自備 Key 依格式判斷，`AIza` 開頭走 Gemini、其餘走 Command Code，模型選單新增 `gemini-3.1-flash-lite`、`gemini-3.5-flash-lite`；（3）同步 [中繼伺服器部署說明.md](dev/中繼伺服器部署說明.md) 第三至六章與 [實作規格書.md](dev/實作規格書.md) 第七章金鑰說明，FP-003 追加處理紀錄。費用估算：每次送審兩支呼叫，輸入約 4,500 token、輸出約 1,700 token 以內，`gemini-3.1-flash-lite` 每 100 萬 token 輸入 0.25、輸出 1.50 美元，約 0.004 美元一次；全站每日上限 600 次呼叫時，最多約 1.2 美元一天。驗證：`node worker/build.mjs --check` 同步；以模擬 fetch 實跑 Worker：有 Gemini 金鑰時網址、模型與檔位正確，只有 Command Code 金鑰時行為與原本相同，無金鑰回 503，上游 403 時回 502 並附 `upstream_status`。尚未以真實 Gemini 金鑰實測。

## [2026-12-24 00:20] git | 新增簡報分支並上傳期末簡報 PPTX 與 PDF | 全域
- **執行代理**：Antigravity by Google DeepMind
- **模型版本**：Gemini Helium (XHigh)
- **具體變更**：依使用者指示建立獨立分支 `deliverables/final-presentation`（自 `origin/main` 分出，不更動 `main`），調整 `.gitignore` 僅排除 `deliverables/*.mp4` 與 `deliverables/~$*`，並將期末簡報 `deliverables/炎上大作戰_期末專案簡報_v2.pptx` 與 `deliverables/炎上大作戰_期末專案簡報_v2-2.pdf` 納入版控與推送至遠端，方便於 Windows 電腦檢視。介紹影片 `deliverables/炎上大作戰_介紹影片_v3.mp4`、`recordings/` 錄影素材與 `.claude/launch.json` 維持不納入版控。

## [2026-12-24 16:06] update | 修訂期末簡報文字、內嵌字型並匯出 v2-3.pdf | #文件
- **執行代理**：Antigravity by Google DeepMind
- **模型版本**：Gemini Helium (XHigh)
- **具體變更**：依使用者指示修訂 `deliverables/炎上大作戰_期末專案簡報_v2.pptx`（分支 `deliverables/final-presentation`）：（1）移除第 25、27、30 頁共 3 個紅色虛線提醒框，將第 1 頁填為「個人專案　曾智屏　11457088」；（2）核對 `origin/main` 與 [index.html](../index.html) 修正內容：第 5 頁補上 12/24 啟用 JSON 模式後平均 1.7～1.9 秒、第 13 頁欄位 `ghostwrite` 改為 `ghostwrite_suspect` 並區分 AI 4 種與前端 2 種紅旗、第 15 頁將「再乘角色倍率」由炎上度移回掉粉並補齊代筆疑雲「0 題閃避」與身敗名裂「亂碼」條件、第 24／25 頁同步 12/24 已啟用 `response_format` JSON 模式；（3）消除第 2、5、7、13、25、27、29 頁單字與右括號孤行換行；（4）於本機安裝官方開源字型 `Cubic 11`、`Silkscreen` 後，以 PowerPoint 將字型子集內嵌回 `v2.pptx`（含 `Cubic 11`、`Silkscreen`、`DejaVu Sans Mono`、`Noto Sans TC`）並匯出 `deliverables/炎上大作戰_期末專案簡報_v2-3.pdf`（內嵌 `Cubic_11`、`Silkscreen-Regular`、`DejaVuSansMono`；Windows PowerPoint PDF 匯出對 `NotoSansTC-VF.ttf` 以 `MicrosoftJhengHei`／`Calibri` 替代），目視確認排版無重疊與缺字。

## [2026-12-24 16:32] update | 修正簡報第 27 頁表格、重匯 v2-4.pdf 並同步至交件資料夾 | #文件
- **執行代理**：Antigravity by Google DeepMind
- **模型版本**：Gemini Helium (XHigh)
- **具體變更**：依使用者截圖回饋修正 `deliverables/炎上大作戰_期末專案簡報_v2.pptx` 第 27 頁：（1）完整移除原 `Claude Duet` 列（含遺留之 2 個黑色底框）；（2）復原表頭「用在哪裡」「我做的事」；（3）將「文案」列上移一列銜接並調整底色為 `#18224C` 以維持交錯條紋，保留乾淨兩行斷行。重新以 PowerPoint 內嵌字型存檔並匯出 `deliverables/炎上大作戰_期末專案簡報_v2-4.pdf`（目視確認第 27 頁無空框與跑版），同時覆寫同步至使用者本機交件資料夾 `炎上大作戰_期末專案簡報.pdf`／`.pptx`。
