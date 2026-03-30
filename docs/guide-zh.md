# Engineering Handoff Skill Suite — 中文操作說明

> 版本：v1.0 | 適用環境：Claude Code (CLI / VS Code Extension)

---

## 概覽

這組 skill 套件解決了設計稿到後端實作之間的「Layer 3 工程交接」缺口。

```
設計師輸出文件
    ↓
/contract-from-design    → contract.md（API 合約）
    ↓  [工程師審閱]
/plan-engineering-tasks  → tasks.md（BE / FE / QA / shared 分工）
    ↓
/apply-backend-from-contract → BE 程式碼 + git commits
    ↓
/openspec-verify-change 或 /opsx-gl-verify（現有 skill）
    ↓
PR / MR → merge
```

**設計原則：**
- 獨立運作，不依賴 OpenSpec CLI 或 GitHub/GitLab CLI 才能啟動
- 入口條件為「有沒有對應文件」，不綁定 skill 執行順序
- BE 只實作 BE lane，FE / QA 工作不會被誤觸

---

## 安裝

將以下資料夾複製到你的專案 `.agent/skills/` 下：

```
.agent/skills/
├── eng-handoff/SKILL.md
├── contract-from-design/SKILL.md
├── plan-engineering-tasks/SKILL.md
└── apply-backend-from-contract/SKILL.md
```

---

## 所需輸入文件

| 文件 | 說明 | 哪個 skill 需要 |
|------|------|----------------|
| `feature-brief.md` | 功能需求 + Given/When/Then 驗收條件 | contract-from-design |
| `design-spec.md` | 設計師規格說明 | contract-from-design |
| `design.md` | 最終設計稿交付（Figma 或設計師輸出） | contract-from-design、plan-engineering-tasks |
| `contract.md` | 上一步產出的 API 合約 | plan-engineering-tasks、apply-backend-from-contract |
| `tasks.md` | 上一步產出的任務清單 | apply-backend-from-contract |

### 文件來源支援格式

每個文件可以是以下任一形式：

- 本地路徑（單一檔案或資料夾）
- GitHub 檔案連結
- GitLab 檔案連結
- Google Drive 共享連結（需設為公開可檢視）

> 若三份文件都在同一資料夾，可直接提供資料夾路徑，skill 會自動解析。

---

## Skill 說明

---

### `/eng-handoff` — 入口偵測器

**用途：** 不確定目前進行到哪個階段時，從這裡開始。

**執行方式：**
```
/eng-handoff
/eng-handoff --docs ./my-design-folder
/eng-handoff --docs https://github.com/org/repo/tree/main/docs
```

**它會做什麼：**
1. 掃描專案目錄，尋找 `feature-brief.md`、`design-spec.md`、`design.md`、`contract.md`、`tasks.md`
2. 根據找到的文件判斷目前階段
3. 告訴你下一步要執行什麼 skill
4. 如果你說 `yes` 或 `go`，會直接幫你執行

**階段判斷邏輯：**

| 找到的文件 | 階段 | 下一步 |
|-----------|------|--------|
| 什麼都沒有 | Phase 0 — 缺少文件 | 請提供文件位置 |
| 有 `design.md`，無 `contract.md` | Phase 1 — 準備生成合約 | `/contract-from-design` |
| 有 `contract.md`（DRAFT 狀態） | Phase 2a — 等待工程師審閱 | 人工審閱 |
| 有 `contract.md`（已確認），無 `tasks.md` | Phase 2b — 準備拆任務 | `/plan-engineering-tasks` |
| 有 `tasks.md`，BE 任務未勾選 | Phase 3 — 準備實作 | `/apply-backend-from-contract` |
| 所有 BE 任務已勾選 | Phase 4 — BE 完成 | `/openspec-verify-change` |

---

### `/contract-from-design` — 生成 API 合約

**用途：** 讀取三份設計文件，產出 `contract.md`（API 合約草稿）。

**執行方式：**
```
/contract-from-design
```
（執行後會詢問文件位置，或接受直接提供資料夾路徑）

**它會做什麼：**
1. 詢問（或接受）三份文件的位置
2. 從各來源取得文件（本地 / GitHub / GitLab / Google Drive）
3. 分析文件，推導出：
   - 哪些 API endpoints 需要建立
   - 每個 endpoint 的 Request / Response schema
   - 共用 Data Types
   - FE 依賴項目（BE 必須提供的欄位）
   - 待釐清的 Open Questions
4. 產出 `contract.md`（帶有 **DRAFT** 狀態）
5. **自動暫停**，等待工程師審閱

**輸出的 contract.md 結構：**
```
# Contract: <change-name>

> Status: DRAFT — Pending engineer review

## API Endpoints
  ### GET /api/xxx
  ### POST /api/yyy

## Shared Types / Data Models

## FE Depends On (BE must provide)

## BE Implementation Notes

## Open Questions
```

**重要：** 這個 skill 產出後會自動停止，不會繼續執行後面步驟。這是刻意設計的人工審閱關卡。

**工程師審閱後需要做：**
1. 打開 `contract.md`
2. 確認或修改每個 endpoint 的 Request / Response 欄位
3. 解決 Open Questions
4. **刪除 `Status: DRAFT` 那行**（這是給下一個 skill 的通行證）

---

### `/plan-engineering-tasks` — 生成工程任務清單

**用途：** 讀取已確認的 `contract.md` + `design.md`，產出分工任務清單 `tasks.md`。

**執行方式：**
```
/plan-engineering-tasks
```

**它會做什麼：**
1. 尋找 `contract.md` 和 `design.md`
2. 檢查 contract.md 是否還是 DRAFT 狀態（若是，會警告並詢問是否繼續）
3. 分析兩份文件，拆解出任務並分配到各 lane
4. 產出 `tasks.md`，包含 4 個 lane

**輸出的 tasks.md 結構：**
```
## shared   ← 前後端共用的型別定義、常數等
## BE       ← 後端實作任務（依依賴順序排列）
## FE       ← 前端實作任務
## QA       ← 單元測試 + E2E 測試任務
```

每個任務格式：
```
- [ ] <任務描述> | owner: BE | AC: GWT#1 | ref: POST /api/xxx
```

**任務完成後輸出摘要：**
```
📊 Task breakdown:
  shared : 2 tasks
  BE     : 5 tasks
  FE     : 6 tasks
  QA     : 4 tasks
  Total  : 17 tasks
```

---

### `/apply-backend-from-contract` — 實作 BE 任務

**用途：** 讀取 `tasks.md`，只實作 BE lane 的任務，每個任務完成後自動 commit。

**執行方式：**
```
/apply-backend-from-contract
```

**前置條件：**
- 必須在 feature branch 上（不能是 `main`、`master`、`develop`）
- 如果不在 feature branch，skill 會停止並提示你切換

**它會做什麼：**
1. 讀取 `tasks.md`，篩選出：
   - `## shared` 下未勾選的任務（BE 編譯時需要）
   - `## BE` 下未勾選的任務
   - **完全跳過** `## FE` 和 `## QA`
2. 列出要實作的任務，詢問確認後開始
3. 對每個任務：
   - 依照 `contract.md` 的規格實作程式碼
   - 實作完立即 `git commit`（commit message 格式：`feat(be): ...`）
   - 在 `tasks.md` 中把 `- [ ]` 改為 `- [x]`
4. 所有任務完成後執行 `git push`
5. 輸出完成摘要，建議下一步執行 verify

**遇到阻塞時：**
如果某個任務無法實作（缺少上下文、規格不清楚），skill 會暫停並詢問：
```
⏸️ BLOCKED on: <任務描述>
選項：
  1. 跳過此任務（標記為 [-] blocked）
  2. 提供額外說明
  3. 在此停止
```

---

## 完整流程示範

### Step 1 — 確認目前狀態
```
/eng-handoff
```
→ 輸出目前是哪個 Phase，告訴你下一步

---

### Step 2 — 生成 API 合約
```
/contract-from-design
```
→ 詢問文件位置，例如：
```
所有文件都在 ./docs/ 資料夾
```
→ 產出 `contract.md`，然後暫停

**工程師手動審閱 contract.md，確認後刪除 DRAFT 狀態行。**

---

### Step 3 — 拆解工程任務
```
/plan-engineering-tasks
```
→ 產出 `tasks.md`，包含 BE / FE / QA / shared 四個 lane

---

### Step 4 — 實作 BE 任務
```
git checkout -b feat/my-feature   # 先切到 feature branch
/apply-backend-from-contract
```
→ 逐一實作 BE 任務，每個任務自動 commit

---

### Step 5 — Verify & PR/MR（現有 skill）
```
/openspec-verify-change   # 或 /opsx-gh-verify / /opsx-gl-verify
/opsx-gh-pr               # GitHub PR
/opsx-gl-mr               # GitLab MR
```

---

## 常見問題

**Q: 三份設計文件必須全部都有嗎？**
A: `design.md` 是必要的。`feature-brief.md` 和 `design-spec.md` 沒有的話 skill 會繼續執行，但合約品質可能下降，Open Questions 會增加。

**Q: contract.md 可以跟 OpenSpec 的 change 資料夾一起用嗎？**
A: 可以。如果目前在 OpenSpec change 目錄下，`contract.md` 和 `tasks.md` 會自動儲存到 `openspec/changes/<name>/` 下。

**Q: GitLab token 沒設定會怎樣？**
A: skill 會停止並顯示設定指令：
```powershell
$env:GITLAB_TOKEN = "glpat-xxx"
```

**Q: Google Drive 文件可以用嗎？**
A: 可以，但必須將共享設定改為「知道連結的人都可以檢視」（public/anyone-with-link）。

**Q: FE 任務什麼時候實作？**
A: 目前 `/apply-backend-from-contract` 只處理 BE lane。FE 任務請把 `tasks.md` 分享給前端工程師，讓他們獨立進行。

**Q: 中途卡關，想重新開始怎麼辦？**
A: 執行 `/eng-handoff`，它會重新掃描文件狀態，告訴你目前進行到哪個 Phase。

---

## 文件儲存位置邏輯

| 情況 | `contract.md` 和 `tasks.md` 儲存位置 |
|------|--------------------------------------|
| 在 OpenSpec change 目錄下 | `openspec/changes/<name>/` |
| 有 `docs/` 資料夾 | `docs/` |
| 其他情況 | 當前目錄 `./` |

---

## 與現有 OpenSpec Skill 的關係

這套 skill 是獨立的，但可以無縫接入現有的 OpenSpec 流程：

```
[新增] /contract-from-design
[新增] /plan-engineering-tasks
[新增] /apply-backend-from-contract
          ↓
[現有] /openspec-verify-change
[現有] /opsx-gh-pr 或 /opsx-gl-mr
[現有] /opsx-gh-merge 或 /opsx-gl-merge
```

不需要修改任何現有 skill 就能使用。
