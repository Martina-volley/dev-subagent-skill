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

For each phase, report what was found (with paths), state the phase, and suggest the next command. If the user says "yes" or "go", invoke the suggested skill.

- **Phase 0**: List missing required documents. Ask user to provide locations. Suggest `/contract-from-design`.
- **Phase 1**: List found documents with paths (note if feature-brief/design-spec missing but proceeding). State contract.md not yet generated. Suggest `/contract-from-design`.
- **Phase 2a**: State contract.md is DRAFT. List the 3 review steps (open → edit → remove DRAFT line). Tell user to return and run `/plan-engineering-tasks` when done.
- **Phase 2b**: State contract.md confirmed. State tasks.md not yet generated. Suggest `/plan-engineering-tasks`.
- **Phase 3**: Show task counts per lane (shared/BE unchecked, FE/QA total). Suggest `/apply-backend-from-contract`.
- **Phase 4**: State all BE tasks complete and branch name. Suggest `/openspec-verify-change` (or `/opsx-gh-verify` / `/opsx-gl-verify`).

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
