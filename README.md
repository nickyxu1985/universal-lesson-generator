# universal-lesson-generator — 萬用教案生成器

> 零月費、系統與資料解耦的自動化教案生成平台。老師輸入主題、選受眾與風格，系統檢索既有知識庫（LLM-Wiki）；沒有資料就由 AI Agent 蒐集 5 篇以上官方／技術文件結構化入庫，最終產出互動 HTML 簡報、教師詳案與 Wiki 三項。

## 目前狀態（2026-12-21，期末簡報繳交）

- **系統**：https://universal-lesson-generator.pages.dev（Cloudflare Pages＋D1＋R2，production branch = develop）
- **Demo 影片**：https://youtu.be/wyEY08WmNFA（69 秒）
- **Obsidian 知識庫**：https://obsidian-publish-poc.pages.dev（教師詳案與 Wiki 發布站；首頁卡片「詳案」直連該教案頁，另有 MD 檔下載；新教案產出後約 2–5 分鐘同步至 Obsidian）
- **成品**：9 份教案，涵蓋國小／國中／高中三學段（visual 圖解版為主，含 1 份 inquiry 探究版），首頁可點閱簡報與詳案。
- **教學風格**：story／hands_on／exam／visual／lecture／inquiry／game 七種，前端下拉、後端驗證、D1 CHECK 已全對齊。
- **流程**：輸入主題與受眾（學段）→ Cloudflare 前端與閘道（Turnstile 機器人驗證＋Workers AI `@cf/meta/llama-3.1-8b-instruct-fast` 主題檢查＋每日限額）→ n8n 調度中心在 Slack 開討論串派工（1 Job = 1 Thread，串裡 @ 訊息由 n8n 轉發給對應 AGENT 喚醒）→ 內容製作（判定年級科目→查來源：K12 查均一、非課綱查官方文件→Cue 整理知識庫→Instinct 先驗證→Muse 製作簡報與詳案）→ Instinct 獨立驗證後上線。
- **main 分支**：2026-12-21 已合併 develop（PR #18）。

## 現在是哪個階段：期末專案基建（W10 已繳交）

- **W10 已繳交：2026-11-23 07:05**（10 分），只做兩件套：LLM-Wiki＋教學 HTML 簡報。**Obsidian 教師詳案是期末才加，W10 不做**。
- **期末專案 due：2026-12-26 23:59**（100 分）。目前階段是**基建（build the base），不是上線營運**。
- **主題**：通用教案產生器 — 以自動流程選型為例。**受眾**：國小／國中／高中。**風格**：story／hands_on／exam／visual。
- 期末完整規格見 `docs/final-spec.md`；W10 POC 範圍見 `docs/w10-poc-scope.md`。

## 期末專案 A 進度：CF 前端守門（5 切片全數完成並上線）

上線位址：[universal-lesson-generator.pages.dev](https://universal-lesson-generator.pages.dev)（Cloudflare Pages，production_branch = develop；D1 `universal-lesson-generator`，R2 `universal-lesson-generator-wiki`）。

| 切片 | 內容 | PR | 合併 | 部署 |
|---|---|---|---|---|
| 1 | 5 支查詢 API（lessons／recent／html／note／wiki） | #13 | 3c4fda50 | cf28c0f4 |
| 2 | POST /api/generate（AI 守門＋quota） | #14 | 3a5f2103 | f12d5798 |
| 3 | POST /api/internal/job-update（n8n 回報） | #15 | 4354ef96 | 3c83da7b |
| 4 | 四頁（首頁／wiki／s/:id／admin）＋ Turnstile 接線點 | #16 | bd711d8b | 1a572fa0 |
| 5 | /api/admin/* 後端（分類 CRUD、教案中繼資料、刪除＋R2 清理、quota、jobs）＋ lessons.tags／admin_status | #17 | 7c033154 | ea46d858 |

- 切片 5 經 4 輪重審通過（刪除失敗路徑：R2 刪失敗回 502、列與 keys 保留可重試；公開端點只取 admin_status = active；admin 畫面顯示「清理中／清理失敗」標籤與「重試清理」按鈕）。
- **管理端點已上 Cloudflare Access**（2026-11-23）：`/api/admin/*` 與 `/admin/*` 只允許 nickyxu@gmail.com；公開端點（首頁、recent、lessons、wiki）不受影響。登入方式：Email OTP **已確認收不到信**（路徑限定的 app 不觸發 OTP 郵件，使用者 2026-11-23 18:29 確認）；**Cloudflare 帳號登入已試過正常**，是目前可用的登入方式。匿名實測（2026-11-23 17:12）：`/api/admin/*`、`/admin/` 皆 302 到登入頁，公開端點仍 200。注意：preview 與 production 共用同一顆 D1 與同一個 R2 bucket，preview_branch_includes 為 `*`，將來若產生預覽部署，其 hostname 不在現有 Access 保護範圍內，需另外處理。
- D1 migrations 0001＋0002（lessons.tags）＋0003（lessons.admin_status）＋0004（jobs.reassign_count，T5 用）皆已在線上 schema；線上無 d1_migrations 紀錄，係直接套用 ALTER TABLE，切勿重跑。

## 期末專案 B 進度：n8n 編排（全數完成並通過測試，2026-11-23）

主流程 `lesson-generator-orchestrator`（n8n，webhook `POST https://n8n.penghu.cyou/webhook/lesson-generate`，Header Auth `X-Secret-Token`）；Fleet Router（Slack @mentions）負責接 Thread 回覆；超時檢查 `lesson-generator-timeout-checker`（每 10 分鐘）。

| 測試 | 內容 | 結果 |
|---|---|---|
| T1 | webhook → Slack 開 Thread → D1 30%（B1 核心） | ✅ 通過（16:32） |
| T2/T3 | Cue 在 Thread 回 Wiki → 寫 Wiki → D1 55%（B2 回覆） | ✅ 通過（17:02） |
| T4 | Wiki 55% → @Instinct 派 Stage 2 → 簡報＋詳案 → D1 done/100（B3） | ✅ 通過（17:12–17:20，簡報頁 HTTP 200） |
| T5 | 12 分鐘逾時改派一次（Stage 1 改派 Instinct／Stage 2 改派 Cue），第二次逾時標失敗；遲到回覆擋下（Wiki／lesson 皆回 409） | ✅ 通過（17:35–18:05） |
| T6 | webhook 錯 token → 403；job-update 缺 token → 401 | ✅ 通過（16:41） |

- **B1**：webhook → Post Header（Slack，Nicky 身份）→ Job Update 30% → `Wiki Hit?` 分支。Wiki 已存在（wiki_hit=true）直接進 Stage 2（修正前該分支未接會 500）。
- **B2**：Stage 1 派 Cue（email，Cue 回在 Slack Thread，固定格式 `Job ID / Topic / Summary / ---WIKI-START--- / ---WIKI-END--- / Sources`）→ Fleet Router 規則 6 接住 → 寫 Wiki（R2＋D1）→ D1 55% → Thread 確認。
- **B3**：Wiki 完成 → 讀 job（topic／audience／style）→ @Instinct 派 Stage 2（lesson_id = `lsn_<job_id>`）→ Fleet Router 規則 7 接住簡報＋詳案（`---SLIDES-START---`／`---NOTE-START---`）→ 寫教案（R2＋D1）→ D1 done／100＋lesson_id → Thread 完成通知。
- **T5**：`lesson-generator-timeout-checker` 每 10 分鐘檢查 35%／55% 停留逾 12 分鐘的 job；重派一次（reassign_count 1），第二次逾時標 failed。內部端點 `GET /api/internal/jobs-stuck`；Wiki／lesson 寫入端點有進度防護（遲到回覆回 409，不復活已前進的 job）。
- 內部端點（供 n8n 用，X-Secret-Token）：`POST /api/internal/wiki`、`POST /api/internal/lesson`、`GET /api/internal/job-status`、`GET /api/internal/jobs-stuck`、`POST /api/internal/job-update`（支援 reassign_count）。
- 詳細設計與測試紀錄見 `docs/handoffs/final-project-b-n8n.md`。

## 尚未做的部分

- **C．Hark 轉發重建**：見 `specs/handoff.md` §3。
- **D．內容擴充**：Obsidian notes 層；3 受眾 × 4 風格＝12 組合，POC 只驗了 1 組；Wiki 依 SPEC §7.4 增量（≥2,000 字＋定義／運作方式／例子／適用情境與取捨／常見錯誤）。
- **E．治理**：main 分支保護未開、期末專案監看排程、SPEC §7.3 muse 排除條款修訂、fleet.md 更新、key_questions 回顧；缺 `specs/AGENTS.md`、`specs/skill.md`、`specs/task.md`、`specs/obsidian-note-spec.md`（SPEC §9 Phase 1 要求）。
- **尚未接線（上線前須補）**：AI binding 未設定（Workers AI 綁定，`/api/generate` 仍回 503）；完整 happy path（Turnstile＋AI＋n8n）尚未實測；push webhook 不會自動觸發部署（待診斷）；CF 帳號方案未確認（Free-tier 超量會硬失敗，請上 dashboard 核對）。已接線：Turnstile（site key＋secret，2026-11-23 16:04，使用者確認可用）、N8N_WEBHOOK_URL＋N8N_SECRET_TOKEN（Pages 環境變數，production＋preview）。
- **已知小問題**：單引號 FTS 查詢 `q="` 回 500（安全、無洩漏，應為 400）；失敗標籤紅底藍字對比可再改善。

## 成品入口（Job 1 已完成，2026-11-19）

- **LLM Wiki**：[瀏覽頁（5 頁，可點閱）](https://raw.githack.com/nickyxu1985/universal-lesson-generator/develop/wiki/index.html) — 00 總覽、01 固定自動流、02 單一 Agent、03 Multi-Agent、04 選型決策；每則主張標來源 [A]–[E]。原始檔在 [wiki/workflow-selection/](https://github.com/nickyxu1985/universal-lesson-generator/tree/develop/wiki/workflow-selection)（v2 已合併；瀏覽頁目前顯示 v1，v2 重建後同步）。
- **教學 HTML 簡報**：[workflow-selection 高中 × story（10 頁）](https://raw.githack.com/nickyxu1985/universal-lesson-generator/develop/slides/workflow-selection-%E9%AB%98%E4%B8%AD-story.html) — 園遊會故事貫穿，可翻頁、點測驗看答案；原始檔在 `slides/workflow-selection-高中-story.html`。
- **執行證據**：[Job 1 handoff 紀錄](docs/handoffs/w10-poc-001.md)（各站驗收＋版本＋成品入口；老師只看得到 Repo）。

## 流程與迴圈（loop / graph）

```mermaid
flowchart TD
    A[取得資料<br/>Cue ingest：5 篇以上官方來源] --> B[查詢 Wiki]
    B -->|命中| C[整理重點<br/>Hark：教案結構 JSON]
    B -->|未命中| A
    C --> D[檢查內容<br/>Instinct 驗證]
    D -->|通過| E[產生簡報<br/>Hark：套母版成 HTML]
    D -->|失敗| C
    E --> F[終驗<br/>Instinct：操作分頁＋測驗]
    F -->|通過| G[成品進 develop]
    F -->|失敗| E
```

- 重複執行的步驟：查詢 Wiki（每換受眾／風格重查一次）、檢查內容（每階段結束都檢查）。
- 檢查點：階段一驗來源（5 篇是否官方、連結是否有效）、階段二驗受眾對齊（詞彙深度是否符合高中）＋驗簡報結構 JSON 格式。
- 為什麼這樣設計：驗證者永遠與生產者不同人；檢查往前移（來源在 ingest 當下驗，不要等到簡報做好才發現錯）。完整流程與迴圈說明見 `workflow/WORKFLOW.md`；文字版見 `docs/w10-poc-scope.md` §6。

## 作業四步（對照繳交清單）

| 步驟 | 作業要求 | 狀態 |
|---|---|---|
| 一、建立 LLM Wiki | 至少 ingest 5 篇資料 | ✅ 完成 — 5 篇官方來源，[wiki/workflow-selection/](https://github.com/nickyxu1985/universal-lesson-generator/tree/develop/wiki/workflow-selection) |
| 二、教學 HTML 簡報 | 可實際瀏覽，讓不熟悉主題的人理解基本概念 | ✅ 完成 — 16 頁（15 頁 30 分鐘＋課後附錄），[簡報連結](https://raw.githack.com/nickyxu1985/universal-lesson-generator/develop/slides/workflow-selection-%E9%AB%98%E4%B8%AD-story.html) |
| 三、loop / graph 設計 | 哪些步驟重複、哪些地方檢查或重新生成、為什麼這樣設計 | ✅ 完成 — 上節流程圖＋文字說明 |
| 四、一次執行反思 | 哪個節點最常出錯、檢查往前移到哪一步、有沒有因此修改 workflow | ✅ 完成 — [反思稿](https://github.com/nickyxu1985/universal-lesson-generator/blob/develop/docs/reflections/w10-poc-004.md)（v1 vs v2，PR #10） |

繳交清單全文見 `docs/w10-poc-scope.md` §7。

## 分工（定案）

| 角色 | 負責 | 不做的事 |
|---|---|---|
| Instinct | 專職驗證＋結構化進 Wiki（驗 ingest、驗最終 HTML） | 不生產教案、不做美工 |
| Hark | 查 Wiki、驗來源＋Wiki、整理重點、產 HTML＋美工 | 不碰 ingest |
| Cue | ingest 找資料、檢索（Slack @cue 派工：n8n 轉發信箱；或直接 mail） | — |
| Muse | W10 PM：任務協調＋專案 PM（不進產線；Slack @ 不穩定，在主對話對齊） | 不接任何一站（只做協調、追蹤、驗收） |
| 使用者 | n8n 照舊跑（不用改）；開 Slack 期末教案頻道；W10 派工在 #taica-w10-hw；驗收 | — |

## Repo 結構

```
README.md               本檔
.env.example            環境變數範本（期末專題用；W10 沒用到任何 key）
.gitignore              擋 .env
agents/                 各站工作說明：ingest.md、wiki.md、retriever.md（3a）、
                        lesson.md（3b）、slides.md、verifier.md
workflow/WORKFLOW.md    流程圖＋迴圈說明，n8n 匯出也放這
topics/topic.yaml       主題＋受眾＋來源清單（5 個來源 URL 已補齊，Google 候選已排除，見該檔註解）
specs/handoff.md        封閉式 AI 白盒化交接協議（每階段結束的 HANDOFF 格式）
wiki/                   LLM-Wiki 內容，按選型問題分章（5 頁已完成，見成品入口）
slides/                 教學 HTML 簡報（已終驗，見成品入口）
docs/
  w10-poc-scope.md      W10 POC 切片：做什麼、不做什麼
  final-spec.md         期末完整系統開發規格書（SPEC）
  handoffs/             Job handoff 紀錄檔（各站驗收＋版本，作業要的檢查紀錄與反思素材）
```

## 分支：develop / main

- 平常工作都在 **`develop`**。docs／feature 從 `develop` 開出、合併回 `develop`。
- **`main` 只收來自 `develop` 的 PR**，且只在功能驗收＋使用者明確同意後合併。沒有驗收、沒有同意，絕不合併到 `main`。
- 這個 repo 會從 W10 POC 成長成期末專案：W10 交件時打 tag 留版，期末繼續在同一個 repo 上加功能，不另開 repo。
- **PR／issue／merge 一律留名**（見 `specs/handoff.md` §3）：大家共用同一個 GitHub 帳號，沒留名事後不知道是誰做的。

## T0：開工前要先打開的基礎建設

1. 定 repo 名 → 已定：`universal-lesson-generator`（2026-11-19）。
2. GitHub UI 建 repo → 已建（使用者）。
3. 推起手包到 `develop` → 本次推送。
4. 開 Slack 期末教案頻道 #universal-lesson-generator（1 Job = 1 Thread）→ 已開（使用者）；W10 派工仍在 #taica-w10-hw。
5. 補 `topics/topic.yaml` 裡來源 URL → 已補（Cue，2026-11-19；5 篇過 HTTP 200＋內文非空檢查，Instinct 已驗；Google 候選已排除）。
6. n8n 照舊跑，不用改（春川；Cue 的 @cue 通道與每站 timeout 警報照舊）→ W10 在 #taica-w10-hw 開 Thread 派單。

## 成本：$0 / 月

W10 POC 只用 GitHub（免費）＋ Slack 免費版＋ n8n 自架（春川免費 E2，@cue 通道）＋ 各 agent 免費額度，$0/月。Cloudflare Pages／Functions／D1／R2、Workers AI 守門、D1 每日總量閘門、CF 後台金鑰，都是期末專題架構，W10 沒用到，見 `docs/final-spec.md`。
