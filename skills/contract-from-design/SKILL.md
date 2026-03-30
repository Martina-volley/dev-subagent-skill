---
name: contract-from-design
description: Generate contract.md from design documents (feature-brief, design-spec, design.md). Supports local path, GitHub, GitLab, and Google Drive as document sources.
---

Generate an API/integration contract from design documents, ready for engineer review.

## Prerequisites

Three documents required:
- `feature-brief.md` — functional requirements + Given/When/Then ACs
- `design-spec.md` — designer's specification
- `design.md` — final design handoff (from Figma or designer)

---

## Steps

### 1. Resolve and fetch document sources

Follow the fetch protocol in `/fetch-design-docs` to resolve and retrieve all three documents (local path / GitHub / GitLab / Google Drive).

If any document cannot be fetched, stop and explain what's missing.

### 3. Analyze and extract key information

Read all three documents and extract:

From `feature-brief.md`:
- Core feature purpose
- Acceptance Criteria (Given/When/Then scenarios) — label each as GWT#1, GWT#2, etc.
- Business constraints

From `design-spec.md`:
- Component interactions
- Data inputs/outputs expected by the UI
- Any API expectations the designer defined

From `design.md`:
- Concrete UI states and flows
- Data fields visible on screen (→ implies API response fields)
- User actions that trigger backend operations (→ implies API endpoints)

### 4. Generate contract.md

Produce the contract using this structure:

```markdown
# Contract: <change-name>

> Source documents: feature-brief.md + design-spec.md + design.md
> Status: **DRAFT — Pending engineer review**
> Generated: <date>

---

## API Endpoints

<!-- One section per endpoint inferred from design -->

### <METHOD> <path>

- **Purpose**: <what this endpoint does>
- **Trigger**: <which user action or UI state calls this>
- **Request**:
  ```json
  {
    "field": "type — description"
  }
  ```
- **Response (200)**:
  ```json
  {
    "field": "type — description"
  }
  ```
- **Error cases**: <status code: reason>
- **AC reference**: GWT#<n>

---

## Shared Types / Data Models

<!-- Types used across FE and BE -->

### <TypeName>
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| ...   | ...  | ...      | ...         |

---

## FE Depends On (BE must provide)

- [ ] <endpoint or field that FE needs>

---

## BE Implementation Notes

- <Any constraint, business rule, or gotcha from feature-brief>

---

## Open Questions

<!-- Leave blank or fill with questions for engineer review session -->

- [ ] <question>
```

Infer as much as possible from the documents. For genuinely ambiguous areas, add to **Open Questions** rather than guessing.

### 5. Determine output location

Check in this order:
1. If inside an OpenSpec change: save to `openspec/changes/<name>/contract.md`
2. If a project `docs/` folder exists: save to `docs/contract.md`
3. Otherwise: save to `./contract.md` in current directory

Tell the user where the file was saved.

### 6. Pause for engineer review

After saving, output:

```
✅ contract.md generated at <path>

📋 Summary:
- Endpoints defined: <n>
- Shared types: <n>
- Open questions: <n>
- AC references: GWT#1 ~ GWT#<n>

⏸️  PAUSED — Engineer review required

Please review contract.md and:
1. Confirm or edit each endpoint's request/response schema
2. Resolve any Open Questions
3. Align with FE team if needed

When ready, run /plan-engineering-tasks to generate the task breakdown.
```

Do NOT proceed to task generation automatically.

---

## Error Handling

- **Missing document**: List which files are missing, suggest where to find them
- **GitLab token not set**: Show exact PowerShell command to set it
- **Google Drive link is private**: Explain how to change sharing settings
- **Ambiguous design**: Note in Open Questions, do not block generation
