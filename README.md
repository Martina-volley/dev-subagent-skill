# dev-subagent-skill

Engineering Handoff Skill Suite for Claude Code.

Bridges the gap between design handoff and backend implementation.

## Flow

```
design docs
    ↓
/contract-from-design    → contract.md
    ↓  [engineer review]
/plan-engineering-tasks  → tasks.md (BE / FE / QA / shared)
    ↓
/apply-backend-from-contract → BE code + commits
    ↓
verify → PR / MR → merge
```

## Skills

| Skill | Purpose |
|-------|---------|
| `/eng-handoff` | Entry point — detects current phase and routes to next step |
| `/contract-from-design` | Generates API contract from design documents |
| `/plan-engineering-tasks` | Generates lane-structured task breakdown |
| `/apply-backend-from-contract` | Implements BE tasks, one commit per task |

## Install

Copy the `skills/` folder into your project's `.agent/skills/`:

```
.agent/skills/
├── eng-handoff/SKILL.md
├── contract-from-design/SKILL.md
├── plan-engineering-tasks/SKILL.md
└── apply-backend-from-contract/SKILL.md
```

## Document Sources Supported

- Local path (file or folder)
- GitHub file URL
- GitLab file URL
- Google Drive shared link (must be set to public/anyone-with-link)

## Docs

- [中文操作說明](docs/guide-zh.md)
