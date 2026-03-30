---
name: plan-engineering-tasks
description: Generate lane-structured tasks.md from design.md and contract.md. Breaks down work into BE / FE / QA / shared lanes with AC references.
---

Generate a lane-structured task breakdown for engineering handoff.

## Prerequisites

Two documents required:
- `contract.md` — API contract (must be engineer-reviewed, not DRAFT)
- `design.md` — final design handoff

---

## Steps

### 1. Locate documents

Check for documents in this order:
1. Arguments provided (path or URL)
2. Current OpenSpec change directory: `openspec/changes/<active-change>/`
3. `docs/` folder in current project
4. Current working directory

If not found, ask the user for locations using the same multi-source resolution as `/contract-from-design` (local path / GitHub / GitLab / Google Drive).

### 2. Check contract status

Read `contract.md` and check the Status line:
- If `Status: **DRAFT — Pending engineer review**` → warn:
  ```
  ⚠️  contract.md is still marked as DRAFT.
  Please review and remove the DRAFT status before generating tasks.
  Continue anyway? (yes / no)
  ```
- If status is confirmed or user says yes → proceed

### 3. Fetch documents

Apply the same fetch method as `/contract-from-design`:
- Local: read directly
- GitHub: `gh api` or raw URL
- GitLab: `curl` with `$GITLAB_TOKEN`
- Google Drive: export as text

### 4. Extract task sources

From `contract.md`:
- Each endpoint → at least one BE task
- Each shared type → potential shared task
- FE Depends On items → FE tasks
- Open Questions that were resolved → implementation notes

From `design.md`:
- UI components → FE implementation tasks
- UI states (loading, error, empty, success) → FE + QA tasks
- User flows → QA E2E tasks
- Any data validation shown in UI → shared or BE task

Cross-reference with AC (GWT#n) from feature-brief via contract.md references.

### 5. Generate tasks.md

Use this structure:

```markdown
# Tasks: <change-name>

> Source: contract.md + design.md
> Generated: <date>
> Lanes: BE · FE · QA · shared

---

## shared
<!-- Types, models, constants used by both FE and BE -->

- [ ] Define shared TypeDefs: <TypeName> | owner: shared | ref: contract.md#shared-types
- [ ] ...

---

## BE
<!-- Backend implementation tasks, in dependency order -->

- [ ] <task description> | owner: BE | AC: GWT#<n> | ref: <endpoint>
- [ ] ...

---

## FE
<!-- Frontend implementation tasks -->

- [ ] <task description> | owner: FE | AC: GWT#<n> | ref: <component or flow>
- [ ] ...

---

## QA
<!-- Test coverage tasks -->

- [ ] Unit: <what to test> | owner: QA | AC: GWT#<n>
- [ ] E2E: <user flow to test> | owner: QA | AC: GWT#<n>
- [ ] ...
```

**Task writing rules:**
- Each task should be completable in one commit (not too large)
- BE tasks: ordered by dependency (shared types → models → service → controller → tests)
- FE tasks: ordered by dependency (types → components → hooks → integration → states)
- QA tasks: reference specific GWT scenarios
- Every task must have `owner:` and at least one of `AC:` or `ref:`

### 6. Save tasks.md

Save to the same location as `contract.md`.

### 7. Output summary

```
✅ tasks.md generated at <path>

📊 Task breakdown:
  shared : <n> tasks
  BE     : <n> tasks
  FE     : <n> tasks
  QA     : <n> tasks
  Total  : <n> tasks

🔗 AC coverage:
  GWT#1 → <n> tasks
  GWT#2 → <n> tasks
  ...

Next steps:
  → Run /apply-backend-from-contract to implement BE tasks
  → Share tasks.md with FE team for their lane
  → QA tasks can begin test planning now
```

---

## Error Handling

- **contract.md not found**: Run `/contract-from-design` first
- **design.md not found**: Ask for location or source URL
- **No BE tasks inferred**: Confirm with user — may be a FE-only change
- **Ambiguous ownership**: Default to `owner: BE` for data/API tasks, `owner: FE` for UI tasks; add a note
