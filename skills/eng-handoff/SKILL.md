---
name: eng-handoff
description: Orchestrator for the engineering handoff workflow. Detects current phase from available documents and routes to the appropriate skill. Entry point for /contract-from-design → /plan-engineering-tasks → /apply-backend-from-contract.
---

Engineering handoff workflow orchestrator. Detects where you are and guides you to the next step.

## What this does

This is the entry point for the Layer 3 engineering workflow:

```
design.md (from designer)
    ↓
/contract-from-design    → contract.md
    ↓ [engineer review]
/plan-engineering-tasks  → tasks.md (BE / FE / QA / shared)
    ↓
/apply-backend-from-contract → BE code + commits
    ↓
verify → PR → merge (via existing openspec-gh or openspec-gl skills)
```

**Standalone** — does not require OpenSpec CLI or GitHub/GitLab CLI to start.

---

## Steps

### 1. Greet and scan

Output:
```
🔍 Engineering Handoff — scanning for documents...
```

Scan the following locations for documents:
- `openspec/changes/*/` (all active changes)
- `docs/`
- Current directory `.`

Look for: `feature-brief.md`, `design-spec.md`, `design.md`, `contract.md`, `tasks.md`

### 2. Detect current phase

Based on what's found, determine phase:

| Documents present | Phase |
|---|---|
| None of the required docs | Phase 0 — Setup needed |
| `design.md` present, no `contract.md` | Phase 1 — Ready for contract |
| `contract.md` present (DRAFT), no `tasks.md` | Phase 2a — Contract needs review |
| `contract.md` confirmed, no `tasks.md` | Phase 2b — Ready for task planning |
| `tasks.md` present, BE tasks unchecked | Phase 3 — Ready for BE implementation |
| All BE tasks checked | Phase 4 — BE done, next: verify |

### 3. Report status and prompt

**Phase 0:**
```
⚠️  Missing required documents.

To start, I need at least:
  ✗ design.md      — not found
  ✗ feature-brief.md — not found (optional but recommended)

Please provide document locations:
  - Local folder path
  - GitHub / GitLab URL
  - Google Drive link

Then run /contract-from-design
```

**Phase 1:**
```
📄 Documents found:
  ✅ design.md       → <path>
  ✅ feature-brief.md → <path>  (or ⚠️ not found — will proceed without)
  ✅ design-spec.md  → <path>   (or ⚠️ not found — will proceed without)
  ✗  contract.md     — not yet generated

▶️  Next step: Generate contract.md

Run /contract-from-design
— or — say "yes" to run it now.
```

**Phase 2a:**
```
📄 contract.md found — Status: DRAFT

⏸️  Engineer review required before proceeding.

Please:
  1. Open contract.md at <path>
  2. Review and edit endpoints + schemas
  3. Remove the "DRAFT" status line when confirmed
  4. Come back and run /eng-handoff (or /plan-engineering-tasks)
```

**Phase 2b:**
```
📄 contract.md — confirmed ✅
✗  tasks.md — not yet generated

▶️  Next step: Generate task breakdown

Run /plan-engineering-tasks
— or — say "yes" to run it now.
```

**Phase 3:**
```
📄 tasks.md found
  shared : <n> unchecked / <total>
  BE     : <n> unchecked / <total>
  FE     : <n> total (not your lane)
  QA     : <n> total (not your lane)

▶️  Next step: Implement BE tasks

Run /apply-backend-from-contract
— or — say "yes" to run it now.
```

**Phase 4:**
```
✅ All BE tasks complete!

Commits pushed to branch: <branch>

▶️  Next step: Verify implementation

Run /openspec-verify-change (or /opsx-gh-verify / /opsx-gl-verify)
```

### 4. Auto-run if confirmed

If user says "yes" or "go" after a phase prompt:
- Invoke the suggested skill directly
- Pass any document paths already discovered

### 5. Custom document sources

If user provides paths or URLs at invocation:
```
/eng-handoff --docs ./my-design-folder
/eng-handoff --docs https://github.com/org/repo/tree/main/docs
```

- Resolve all three documents from the provided source
- Skip the scan step
- Proceed directly to phase detection

---

## Quick Reference

| Command | When to use |
|---------|-------------|
| `/eng-handoff` | Not sure where you are — run this first |
| `/contract-from-design` | Have design docs, need contract |
| `/plan-engineering-tasks` | Have confirmed contract, need task breakdown |
| `/apply-backend-from-contract` | Have tasks.md, ready to code BE |

---

## Document Source Formats Supported

| Type | Example |
|------|---------|
| Local path | `./docs/design.md` or `C:/Users/.../docs/` |
| GitHub | `https://github.com/org/repo/blob/main/docs/design.md` |
| GitLab | `http://192.168.3.65:1080/Martina/repo/-/blob/main/docs/design.md` |
| Google Drive | `https://docs.google.com/document/d/<id>/edit` (must be public) |
