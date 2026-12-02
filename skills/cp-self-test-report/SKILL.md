---
name: cp-self-test-report
description: >
  CP 後端自測報告產生器：當使用者說「幫我生成自測報告」、「寫自測報告」、「生成測試報告」時，務必使用這個 skill。
  根據任務描述與 codebase 分析，產出可直接貼入禪道後端子任務、同時也儲存為本地 HTML 的完整後端功能自測報告。
  凡是提到「自測報告」、「test report」、「後端測試報告」時，都應主動觸發此 skill。
  不要用在：提測前 review code（改用 cp-code-review）；使用者只說「我要提測了」而沒提到報告時，先確認要 review 還是寫自測報告。
---

# CP 後端自測報告產生器

## 概述

根據任務需求與實際 code，產出一份完整的後端功能自測報告，格式為 HTML。

**產出物：**
- `{task_dir}/test-file-script/task-{編號}-self-test-report.html` — 本地儲存
- 同內容也可直接貼入禪道後端子任務的「任務描述」欄位

**報告結構（依主管指定的禪道官方模板 `references/self-test-report-template.html`）：**
- 每個受影響的後端模組各一個 `<h2>` 區塊，多個模組用 `<hr />` 分隔
- 每個模組內固定四段 `<h3>`：
  1. **功能場景**：表格欄位 測試流程 | API|操作(Input) | 執行結果(Output) | 敘述/驗證點（正向 + 異常各至少一筆）
  2. **資料庫數值核對 (Data Integrity)**：表格欄位 核對目標 | SQL | 執行結果 | 敘述
  3. **單元測試 (Unit Test Reports)**：列出測試組件，留截圖 placeholder
  4. **其他測試結果 (Other Test Results)**：非 API 類驗證（排程 / 導出 / 回調等），留測試情境與截圖

---

## Workflow 模式契約

若由 `cp-backend-workflow` 呼叫，且提供 `task_dir`：

1. 先讀取 `{task_dir}/project-doc/affected-repos.md`，以此限定自測報告的受影響模組。
2. 只針對類型為 `backend`、`backend-base`、`backend-open`，且狀態為 `coding_done`、`reviewed`、`committed`、`pushed`、`mr_ready`、`mr_created` 的 repo 產生正式後端自測章節。
3. `frontend`、`other` repo 不產後端自測章節，只在回報中註明不適用。
4. 狀態為 `pending`、`needs_confirm`、`needs_update`、`blocked`、`not_required` 的 repo 不產生正式自測章節，先回報原因與下一步。
5. 若測試失敗，不得把自測報告或 repo 狀態標記為完成；只能記錄失敗場景、原因與待修正項，並讓 workflow 回到 `needs_update` 或 coding 階段。
6. 完成後回報涵蓋哪些 repo、跳過哪些 repo，以及哪些 repo 仍需確認、需返工或被阻塞。

若沒有 `{task_dir}/project-doc/affected-repos.md`：

1. 先要求補齊 `{task_dir}/project-doc/affected-repos.md`，不產生正式自測報告。
2. 若使用者明確要求臨時草稿，可依目前 repo / 後端開發文件 / diff 推測單一或明確的一組後端 repo 產 draft，並在回報中說明「未找到 affected-repos.md，本次為草稿，未更新 workflow 狀態，不可標記自測完成」。
3. 若可能涉及多 repo 或推測不唯一，不產草稿，先要求補齊 `affected-repos.md`。

## 執行步驟

### Step 1：確認任務資訊

取得：
- **任務編號**
- **任務描述**（或已有的開發文件）
- **禪道衝刺版號**（Scrum sprint version，例如 `1_25_0`）；若由 `cp-backend-workflow` 呼叫，優先使用其傳入的 `task_dir`
- **受影響 repo**：workflow 模式必須先讀 `{task_dir}/project-doc/affected-repos.md`；沒有時要求補齊 inventory，不產正式自測報告。只有使用者明確要求 draft 時，才可依單一明確範圍產草稿

若 `{task_dir}/project-doc/task-{編號}-backend-dev-doc.md` 存在，優先讀取作為設計依據。若由 `cp-backend-workflow` 呼叫，優先使用其傳入的 `task_dir`。若沒有 `task_dir`，先要求使用者或 `cp-backend-workflow` 確認 `task_root` / `task_dir`，不得使用寫死絕對路徑。

若 `task_dir` 中存在以下文件，也必須讀取並對齊測試範圍：

- `{task_dir}/project-doc/pre-dev-brief.html`
- `{task_dir}/project-doc/release-assessment.html`

### Step 2：探索 Codebase

Codebase 根目錄：`~/Documents/cp-code/backend-v2`

若有 `affected-repos.md`，以其中已完成 coding 且非 stale 的後端 repo 為探索範圍；沒有時先要求補 inventory，只有明確要求 draft 時才依任務描述、後端開發文件與 git diff 推測。

針對受影響的服務，找到：
- Controller 的 endpoint 路徑與方法名
- Service 的主要業務邏輯與分支條件
- 驗證規則（`@Valid`、手動 if 判斷、錯誤碼）
- 異常情境（什麼情況會拋錯、拋什麼錯誤碼）
- 資料庫 / Redis 的實際寫入欄位
- 非 API 類流程：頁面操作流程、後台操作入口、定時任務、MQ / event 消費、報表導出、外部回調、手動補償腳本等
- 前後端業務互動流程：前端入口 / 操作步驟、實際呼叫 API、request / response、後端處理結果、DB / Redis 變化、前端回顯 / 錯誤提示

從 code 推導出真實的 Input / Output 範例，而不是憑空想像。

**搜尋重點：**
- 錯誤碼：搜尋 `throw` 或 `ResultCode` / `BizException` 確認實際錯誤碼
- API 路徑：從 `@RequestMapping` / `@PostMapping` 確認完整路徑
- Response 結構：從 DTO 類別確認回傳欄位
- 非 API 入口：搜尋 `@Scheduled`、`@KafkaListener`、`@RabbitListener`、`Job`、`Task`、`Export`、`Callback`、`Consumer`、`Listener`、後台菜單 / route / permission key 等，確認觸發方式與驗證點

### Step 3：設計測試案例

針對每個 API / 功能點，設計：

**正向流程（必有）：**
- 標準成功路徑
- 若有多種合法輸入組合，各設計一筆

**異常流程（必有）：**
- 必填欄位缺失
- 格式錯誤 / 非法值
- 業務邏輯不通過（例如餘額不足、狀態錯誤）
- 權限不足（若有）

若 `pre-dev-brief.html` 或 `release-assessment.html` 已存在，自測案例要覆蓋其中的 P0 / 高風險項目，尤其 DB / Redis 影響與預發驗證重點。

**對應驗收標準（主任務有 AC 時必須）：**
- 每個測試流程開頭標註對應的後端 AC 編號（`【AC-B1】`，以後端子任務的驗收標準為準，含沿用主任務與子任務補充的 AC）；不對應 AC 的補充測試標 `【補充】`。
- 每條後端 AC 至少有一個測試涵蓋；無法測的 AC 在「其他測試結果」說明原因與替代驗證方式。
- 驗收標準仍是「草稿，待確認」時，照草稿對應，並在報告開頭註明 AC 尚未確認。
- 定義見 `cp-task-template` skill 的 `references/zentao-writing-rules.md`。

**非 API / 人工操作流程（必須檢查）：**
- 若功能需要透過後台頁面、前端頁面或營運操作完成，必須在測試案例中記錄操作路徑、前置資料、操作步驟、預期畫面 / DB / API 結果。
- 若功能依賴定時任務、MQ 消費、異步任務、導出、回調、補償腳本等，必須列入「其他測試結果」，描述觸發方式、驗證方式與預期結果。
- 若 Agent 無法實際執行頁面操作、排程或外部系統回調，不可省略；要在報告中明確標記「需開發者自行測試 / 補截圖」，並列出具體要測的步驟與驗證點。
- 不要只寫「需人工測試」；必須寫清楚測什麼、怎麼觸發、看哪個結果判定通過。

**前後端業務互動流程（必須檢查）：**
- Web 系統任務不能只列後端 API 測試；若功能由前端頁面觸發，必須補一條端到端業務流程測試。
- 測試流程要串起：角色 / 權限、頁面入口、操作步驟、前端送出的 request、後端 API / service、DB / Redis 變化、response、前端成功回顯或錯誤提示。
- 若涉及多角色或多狀態，例如商戶 / 交易員 / 客服 / 管理員、審核前後、訂單狀態流轉，要分別列出主要互動流程與異常流程。
- 若 Agent 只能確認後端 code，不能確認前端實際頁面，仍要在報告中列出「需開發者自行確認的前端互動項」，包含頁面路徑、操作按鈕、欄位顯示、錯誤提示與截圖。

### Step 4：建立輸出資料夾（若不存在）

```bash
mkdir -p {task_dir}/test-file-script
```

若沒有 `task_dir`，先停止並詢問任務文件根目錄，不自行建立舊的絕對路徑。

### Step 5：產出 HTML 報告

閱讀 `references/self-test-report-template.html`（主管指定的禪道官方模板）作為格式基礎，依實際測試案例填入完整內容，保持四段結構不變。

**格式要求（要能直接貼進禪道富文本）：**
- 每個模組一個 `<h2>` 標題，模組間用 `<hr />` 分隔
- 每個模組固定四段 `<h3>`：功能場景 / 資料庫數值核對 / 單元測試 / 其他測試結果
- 表格用 inline `style="width:1106.66px;"`，欄位順序照模板不要改
- API 路徑要完整（含 context-path）
- JSON / SQL 範例用 `<pre>` 包裹，排版清楚
- 驗證點要具體可執行，不要只寫「功能正常」
- 頁面操作流程可放在「功能場景」或「其他測試結果」；要包含操作入口、操作步驟、前置資料、預期結果與驗證點
- 前後端業務互動測試應放在「功能場景」；若前端畫面無法由 Agent 實測，仍要列出前端需確認項並標記「需開發者自行測試 / 補截圖」
- 定時任務、異步任務、導出、回調、補償腳本等非 API 驗證必須放在「其他測試結果」；無法由 Agent 代測時，要保留「需開發者自行測試 / 補截圖」提示
- 截圖類（單元測試、其他測試、頁面操作）保留 placeholder 提示，由使用者或開發者補圖

### Step 6：儲存並回報

儲存到：
```
{task_dir}/test-file-script/task-{編號}-self-test-report.html
```

回報：
- 檔案路徑
- 涵蓋了哪些服務、幾個測試場景
- 哪些地方需要使用者補充真實測試數據（例如需要先建資料的前置條件）

---

## 重要原則

- **從 code 推導，不要憑空填寫**：API 路徑、錯誤碼、Response 欄位都要從 codebase 確認
- **正向 + 異常都要有**：只有 happy path 的報告是不完整的
- **頁面與非 API 流程不能漏**：後台頁面操作、定時任務、MQ / event、導出、回調、補償腳本等，要嘛列入測試紀錄，要嘛明確告知開發者自行測試並補結果
- **前後端互動要串完整**：Web 系統的核心業務流程要從頁面操作一路驗到 API、DB / Redis、response、前端回顯 / 錯誤提示；不能只測後端 API 就當作業務流程完成
- **驗證點要可執行**：測試人員看到驗證點，要能直接對照結果判斷是否通過
- **JSON 要格式化**：Input / Output 的 JSON 要縮排排版，方便閱讀

---

## 參考資料

- `references/self-test-report-template.html` — 報告 HTML 格式模板
- `{task_dir}/project-doc/task-{編號}-backend-dev-doc.md` — 同任務的開發文件（若已存在）
- `~/Documents/cp-code/backend-v2/backend-agent-skill/AGENTS.md` — 系統架構
