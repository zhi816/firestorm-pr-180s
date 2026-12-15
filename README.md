# 炎上大作戰：危機公關 180 秒

**Firestorm PR: 180s Crisis Survival**

> 百萬訂閱一夕歸零，今晚你是全身而退，還是被釘在公審恥辱柱上？

一款網頁上的危機公關模擬遊戲。你扮演剛翻車的網紅，要在 180 秒內寫出道歉聲明。AI 會扮演 6 種網友留言公審你，再由 AI 裁判挑出聲明的漏洞、算出掉粉數，最後產生一張突發新聞頭條圖卡。

期末專題作業。純前端單一網頁，部署在 GitHub Pages。

**線上遊玩：<https://zhi816.github.io/firestorm-pr-180s/>**（電腦與手機皆可，免安裝；未設定 API Key 時以離線模式完整遊玩）

---

## 遊戲流程

| 階段 | 內容 |
| :--- | :--- |
| 0. 選角色 | 4 位網紅人設任選（美妝、遊戲實況、知識型、美食），數值與弱點各不同 |
| 1. 爆料登場 | 依角色抽一則荒謬翻車事件（標準 10 則），亮出網友的三大質疑 |
| 2. 180 秒寫聲明 | 勾選公關策略（影片形式、話術），親手寫聲明稿 |
| 3. AI 公審 | 6 種人設的網友留言轟炸，AI 裁判逐題判斷有沒有回應、挑出敗筆 |
| 4. 結局 | 4 種結局加 1 個隱藏結局，以及可下載的像素新聞卡 |

看完裁決後可以「緊急撤回」一次，依照 AI 挑出的毛病修改後重新送審（Human-in-the-loop Reflection 閉環），代價是截圖已經流出。

## 技術概要

- 單一 `index.html`（HTML + CSS + JS），不需要 npm 建置；另含 Cloudflare Worker 中繼程式（`worker/`）代管金鑰，玩家不必輸入 Key 即可使用 AI 判讀
- LLM：Command Code Provider API（OpenAI 相容格式）。AI 只負責判讀與寫留言，分數與結局由前端固定公式計算
- 沒有 Key 或 API 故障時，自動改用離線模式（關鍵字判讀＋同一套公式），任何人點開都能玩
- 美術方向：像素 RPG × 社群介面（原則與決策見 [DESIGN.md](DESIGN.md)，細節見 [美術設計規格書](docs/art/美術設計規格書.md)）

## 專案結構

```text
firestorm-pr-180s/
├── README.md                 專案首頁（本檔）
├── AGENTS.md                 AI 協作與維護手冊（規範唯一真實來源）
├── DESIGN.md                 美術與介面方向紀錄（已定／待決／否決／版本歷程）
├── CLAUDE.md                 Claude Code 自動載入入口（指向 AGENTS.md）
├── index.html                遊戲本體（單檔，部署於 GitHub Pages）
├── worker/                   Cloudflare Worker 中繼伺服器（代管金鑰、組裝 Prompt、限流）
├── .agents/skills/           開發、稽核與 Git 同步專屬 Skill 正本
├── .claude/skills/           Claude Code 轉介檔（指向 .agents/skills/）
└── docs/
    ├── index.md              文件總目錄：每份文件一句話摘要
    ├── log.md                工作與決策紀錄（Append-only，只新增、不改寫）
    ├── todo.md               待辦任務看板（TD-NNN；手機端指派入口，完成即刪）
    ├── issues.md             未結問題清單（FP-NNN；已結案歸檔至 issues/closed/）
    ├── proposal/             企劃：為什麼做、玩什麼
    ├── dev/                  程式：狀態機、API、Prompt、Canvas
    ├── art/                  美術：風格、元件、素材、樣張
    │   └── samples/          可直接開啟的風格樣張
    ├── assets/               流程圖等圖片
    └── archive/              早期原始稿（只讀不改）
```

## 從哪裡開始讀

| 你想知道 | 讀這份 |
| :--- | :--- |
| AI 怎麼接手開發、日誌／待辦／Git 規則 | [AGENTS.md](AGENTS.md) |
| 現在還有哪些待辦可以指派（`TD-NNN`） | [docs/todo.md](docs/todo.md) |
| 目前有哪些已知問題或規格衝突（`FP-NNN`） | [docs/issues.md](docs/issues.md) |
| 美術定案了什麼、什麼方案已否決 | [DESIGN.md](DESIGN.md) |
| 這個專案在做什麼、為什麼 | [docs/proposal/期末專案提案.md](docs/proposal/期末專案提案.md) |
| 程式怎麼寫 | [docs/dev/實作規格書.md](docs/dev/實作規格書.md) |
| 畫面長什麼樣子（Design Token、像素規格） | [docs/art/美術設計規格書.md](docs/art/美術設計規格書.md) |
| 全部文件清單 | [docs/index.md](docs/index.md) |

## 目前進度

- [x] 提案與遊戲流程
- [x] 程式實作規格書
- [x] 美術設計規格書 v1（擬真介面方向，已封存）
- [x] 美術風格改為像素 RPG，完成風格樣張 v1（[開啟樣張](docs/art/samples/像素風格樣張_v1.html)）
- [x] 手機版排版 v2 樣張（[開啟樣張](docs/art/samples/像素風格樣張_v2.html)，待實機確認）
- [x] 結局畫面（新聞卡、診斷書）像素版樣張 v3（[開啟樣張](docs/art/samples/像素風格樣張_v3.html)，待確認）
- [x] 美術設計規格書改寫為像素 RPG 版本（v2，暫定）
- [x] 導入結構化協作文件架構（`AGENTS.md`、`DESIGN.md`、`docs/todo.md`、`docs/issues.md`）與專屬 Skill 工具鏈
- [x] 遊戲流程 v2 定案：選角色、裁決頁、撤回限 1 次、前端計分、4 位角色與 10 則事件（[角色與事件庫](docs/dev/角色與事件庫.md)）
- [x] `index.html` 第一版：雙端版面、狀態機與撤回閉環、4 位角色、10 則事件、離線判讀與計分、結局新聞卡與診斷書（離線可完整遊玩）
- [x] 介面 v2：電腦版像素作業系統視窗（固定比例等比縮放）、手機 App 版面（底部行動按鈕＋進度分頁）、流程操作與動畫重整
- [ ] 角色點陣精修（對應 `TD-010`）
- [ ] 離線判讀與計分公式（對應 `TD-011`）
- [ ] 串接 Command Code API（對應 `TD-006`）
- [x] Cloudflare Worker 中繼伺服器：玩家免輸入金鑰即可使用 AI 判讀，失敗時改用玩家自備 Key 或離線模式
- [ ] Canvas 新聞圖卡與音效（對應 `TD-007`）
- [x] GitHub Pages 部署（只發布 `index.html`）
- [ ] 手機實機測試、全流程驗收與 Demo 影片（對應 `TD-008`、`TD-009`）

## 授權與素材出處

- 中文像素字型：[俐方體 11 號（Cubic 11）](https://github.com/ACh-K/Cubic-11)，免費授權，可商用與再散布
- 遊戲中的角色與頭像皆為程式繪製的點陣圖
- 遊戲中的新聞台、社群平台、人物皆為虛構
