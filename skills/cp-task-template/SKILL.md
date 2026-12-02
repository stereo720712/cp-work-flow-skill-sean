---
name: cp-task-template
description: >
  CP 禪道任務模板產生器：當使用者描述一個 CP 任務的需求內容，或說「幫我建任務模板」、「生成禪道需求」、「寫禪道任務」、「幫我寫任務描述」時，務必使用這個 skill。
  接收使用者描述的任務內容後，產出三份可直接貼入禪道的 HTML 模板：主任務描述、後端子任務描述（含自測報告框架）、前端子任務描述（改動表格）。
  凡是提到「禪道模板」、「任務描述」、「建任務」、「寫任務」、「禪道需求」、「CP ticket」、「創建任務資料夾」、「建立任務資料夾」、「建任務資料夾」、「開任務資料夾」，或給了禪道任務 URL（task-view-XXXX）時，都應主動觸發此 skill。
---

# CP 禪道任務模板產生器

## 前置需求

若要從禪道任務 URL 自動讀取內容，執行環境必須已安裝並啟用 **Chrome 瀏覽器 MCP 套件／擴充功能**，且可使用下列工具：`tabs_context_mcp`、`navigate`、`get_page_text`（或 `read_page`）。

啟動 URL 讀取流程前，先確認上述 Chrome 工具可用。若未安裝、未啟用或無法登入禪道，告知使用者 Chrome 前置條件未完成，並請其直接貼上任務內容後再繼續；不要假設可以透過 shell 自動安裝或讀取登入中的禪道頁面。

## 概述

根據使用者描述的任務需求，產出三份結構化 HTML，可直接貼入禪道對應任務的「任務描述」欄位。

**撰寫定義一律依 `references/zentao-writing-rules.md`**（需求背景、需求內容、前後端業務梳理、驗收標準、需求變更紀錄的定義與檢查點）。產出前先讀該檔。

**產出物：**
1. **任務資料夾**：以 `cp-task-folder-template` 建立 `task-{編號}/`（含 project-doc / test-file-script / tool / handoff / end-version-report / other 六分類 + README + workflow state + affected repos）
2. **主任務描述** HTML（需求背景、需求內容、前後端業務梳理、驗收標準草稿、影響服務、估時、需求變更紀錄）
3. **後端子任務描述** HTML（後端需求內容、業務梳理、驗收標準、與主任務的差異 + 實作說明 + 自測報告框架）
4. **前端子任務描述** HTML（前端需求內容、業務梳理、驗收標準、與主任務的差異 + 改動表格）
5. **會議與收尾文件**：`task-estimation.html`、`pre-dev-brief.html`、`business-brief.html`、`release-assessment.html` 由流程階段產出；MR 後再產交付測試部門的測試場景用例 `test-scenarios.html`

---

## 執行步驟

### Step 1：取得任務資訊

**若使用者提供了禪道任務 URL**（形如 `zentao.*/task-view-{編號}.html`）：
先確認 Chrome 瀏覽器 MCP 套件／擴充功能已安裝並啟用，且目前工作階段可呼叫 Chrome 工具；確認後才用 Chrome 瀏覽器工具讀取該頁再往下走——
`tabs_context_mcp`（取得 tab）→ `navigate` 到該 URL → `get_page_text` / `read_page` 取內容。

若 Chrome 工具不可用或禪道尚未登入，請使用者貼上任務標題與內容，改依貼上的內容執行後續步驟。
URL 裡的 `task-view-{編號}` 即任務編號。從頁面取得任務標題、情境、影響範圍。

從使用者描述（或禪道頁）中識別以下資訊：

- **任務標題**：影響的系統（如【管理後台】【收銀台】）+ 功能描述
- **需求背景**：為什麼要做、影響誰、不做的風險
- **需求內容**：要做的事（已定案的結論）與待確認事項
- **驗收線索**：使用者或禪道已提到的驗收條件、預期結果、不做範圍
- **後端影響範圍**：哪些服務需要改動、改了什麼
- **前端影響範圍**：哪些前端 repo 需要改動、改了什麼
- **任務編號**（若已知）：CP-XXXX

若有明顯缺少的資訊（例如完全不知道影響哪些服務），主動詢問，每次只問 1~2 個問題。

### Step 2：以模板建立任務資料夾

先確認**任務編號**（如 `task-49555`）；若不明，先問使用者。

接著確認**禪道衝刺版號**（Scrum sprint version，例如 `1_25_0`）、**任務文件根目錄**與最終 `task_dir`。不要把根目錄寫死。

確認順序：

1. 若 `cp-backend-workflow` 已傳入 `task_root` 或 `task_dir`，優先使用傳入值。
2. 若使用者已提供任務目錄，直接確認是否沿用。
3. 若未提供，先詢問要放在哪個任務文件根目錄；可建議預設值，但必須讓使用者確認。
4. 預設根目錄只作 fallback：`~/Library/Mobile Documents/com~apple~CloudDocs/Obsidian Vault/pte-work/cp/cp-normal-task/{衝刺版號}/`。
5. 最終 `task_dir` 一律明確寫成：`{task_root}/task-{編號}`。

拿到並確認 `task_dir` 後，以資料夾模板複製一份：

```bash
cp -r ~/.claude/skills/cp-task-template/references/task-folder-template \
      {task_dir}
```

建立後資料夾內含六個分類子資料夾、README、`handoff/workflow-state.md`、`handoff/requirement-changes.md`、`project-doc/affected-repos.md`，以及供 `cp-task-dev` 使用的需求分析、TDD 測試計畫和開發進度模板。後續產出的三份 HTML 建議存到 `task-{編號}/project-doc/`。

建立任務資料夾後，初始化：

- `handoff/workflow-state.md`：填入 task id、任務標題、禪道衝刺版號、task dir、初始文件狀態。
- `handoff/requirement-changes.md`：保留 `R0 - 初始需求`，將初始任務內容摘要填入「現在」。
- `project-doc/affected-repos.md`：根據任務描述先填入可能受影響 repo；不確定的 repo 標記 `needs_confirm`，明確不需要處理但相關的 repo 標記 `not_required`。
- 會議前置文件（`task-estimation.html` / `pre-dev-brief.html` / `business-brief.html` / `release-assessment.html`）**不在建立階段初始化**，由 `cp-backend-workflow` 在「任務估時」與「會議前置文件」階段依當下內容產出 HTML，直接放 `project-doc/`。模板不放空殼檔。
- `end-version-report/test-scenarios/`：MR 建立後由 `cp-backend-workflow` 產出 `test-scenarios.html`（測試場景用例），模板不放空殼檔。

若使用者後續補充或修改需求，不要覆蓋初始內容；交由 `cp-backend-workflow` 追加需求版本並標記需要更新的階段。

**一律用上面的 `cp -r` 複製整個 `references/task-folder-template`，禁止手工 `mkdir` 逐個建資料夾**——手建一定會漏掉標準骨架（只寫個 overview 就是這樣來的）。但目標根目錄與 `task_dir` 必須先確認，不得直接使用寫死路徑。

若目標資料夾已存在，先告知使用者、不要覆蓋，問要不要沿用或改名。

### Step 3：產出主任務描述 HTML

閱讀 `references/main-task-template.md`，根據任務資訊填入模板，產出完整 HTML。

重點：
- **需求背景**只寫為什麼、影響誰、不做的風險；不要放根因分析、做法或進度
- **需求內容**每條都是結論；資訊不足或未定案的放「待確認事項」，不要寫「看能否」
- **業務梳理**分「業務規則」與「實作摘要」，前後端各一段；建立時資訊不足可先寫已知規則，其餘標 `{待補充}`；前端無改動寫「無前端改動」
- **驗收標準**依已知需求起草後端 AC-B、前端 AC-F，標題保持「草稿，待確認」，並提醒使用者交給 banana、Yuna、主管確認
- **估時**只列實際工作項目，不保留 `ex：` 範例列
- 影響服務列出所有相關後端服務與前端專案，branch 留空
- 需求變更紀錄先寫 `R0 {日期}：初始需求`

### Step 4：產出後端子任務描述 HTML

閱讀 `references/backend-subtask-template.md`，根據任務資訊填入模板，產出完整 HTML。

重點：
- 需求背景引用主任務；後端需求內容、業務梳理、驗收標準用開發者的理解另寫一份，把主任務不明確處寫清楚
- 列出「與主任務的差異／補充」，沒有寫「無」；子任務補充的 AC 標「（子任務補充，待確認）」
- 修改內容具體說明每個服務改了什麼
- 測試流程開頭標註對應的後端 AC 編號
- 每個受影響的後端服務建立一組測試表格
- 測試案例要涵蓋正向流程和主要異常流程
- API 路徑、Input/Output 盡量根據描述推斷，若不確定用 `{待補充}` 標示
- 驗證點要具體可執行

### Step 5：產出前端子任務描述 HTML

閱讀 `references/frontend-subtask-template.md`，根據任務資訊填入模板，產出完整 HTML。

重點：
- 每個受影響的前端 repo 各一行
- 改動範圍條列具體改動項目
- 自測以使用者操作角度描述驗證點
- 前端需求內容、業務梳理、驗收標準另寫一份，列出與主任務的差異／補充

### Step 6：呈現結果

依序呈現三份內容，標示清楚各自貼到哪個任務：

```
📋 主任務描述（貼到主任務「任務描述」欄位）
---
[HTML 內容]
---

📋 後端子任務描述（貼到「後端」子任務「任務描述」欄位）
---
[HTML 內容]
---

📋 前端子任務描述（貼到「前端」子任務「任務描述」欄位）
---
[HTML 內容]
---
```

---

## 重要原則

- **文件依分級產出**：`task-estimation.html` 與 `pre-dev-brief.html` 是必要文件；`business-brief.html`、`release-assessment.html` 依任務分級與上線風險產出。
- **HTML 格式輸出**：必須是可直接貼入禪道的 HTML，不是 Markdown。
- **主任務與子任務各寫一份**：主任務是需求方的版本；寫主任務的人未必足夠理解，所以後端、前端子任務各自也寫需求內容、業務梳理、驗收標準。兩邊不一致要在子任務列出差異並與需求方確認。主任務由需求方維護，開發不修改；每個人把自己負責的子任務說明清楚即可（見 `references/zentao-writing-rules.md`）。
- **驗收標準只能起草**：Agent 產出的驗收標準一律標「草稿，待確認」，不得自行標為已確認。
- **不確定的地方用 `{待補充}` 標示**：讓使用者知道哪裡需要自己補充，不要憑空捏造 API 細節。
- **業務邏輯要說人話**：描述要清楚，讓不熟悉這個功能的隊友也能看懂。
- **資料夾一律套模板**：建任務資料夾只能 `cp -r` 複製 `references/task-folder-template`，不要手工 `mkdir`，否則會漏標準骨架。
- **任務根目錄先確認**：建立資料夾前先確認 `task_root` / `task_dir`；預設路徑只能作建議，不得未經確認直接建立。
- **開發前會議材料**：任務資料夾建立後，交由 `cp-backend-workflow` 判斷 simple / complex；所有任務都先用 `grill-me` 釐清，simple 使用輕量 grill，complex 使用完整 grill，再產出 `pre-dev-brief.html`，並依規則產出 `business-brief.html` 與 `release-assessment.html`。測試場景用例在 MR 建立後才生成。

---

## 參考範本

- `references/zentao-writing-rules.md` — 禪道任務撰寫規範（各區塊定義、子任務分工、檢查點）
- `references/main-task-template.md` — 主任務描述 HTML 格式與說明
- `references/backend-subtask-template.md` — 後端子任務 HTML 格式與說明
- `references/frontend-subtask-template.md` — 前端子任務 HTML 格式與說明
