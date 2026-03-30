---
name: apply-backend-from-contract
description: Implement only the BE-lane tasks from tasks.md, guided by contract.md. Commits each task individually. Does not touch FE or QA tasks.
---

Implement backend tasks from the engineering task breakdown, one commit per task.

## Prerequisites

Two documents required:
- `contract.md` — API contract (engineer-reviewed)
- `tasks.md` — lane-structured task list (must have BE lane)

Must be on a feature branch (not main/master/develop).

---

## Steps

### 1. Locate documents

Check in this order:
1. Arguments provided
2. Current OpenSpec change directory: `openspec/changes/<active-change>/`
3. `docs/` folder
4. Current working directory

If any document needs remote fetching, follow the protocol in `/fetch-design-docs`.

### 2. Branch safety check

```bash
git branch --show-current
```

- If on `main`, `master`, or `develop` → **stop**:
  ```
  ⛔ You are on <branch>. Please switch to a feature branch first.
  Suggested: git checkout -b feat/<change-name>
  ```
- If on a feature branch → announce: "Working on branch: <branch-name>"

### 3. Read and filter BE tasks

Parse `tasks.md`:
- Collect all tasks under the `## BE` section
- Also collect unchecked tasks under `## shared` (shared tasks may be needed for BE to compile)
- Skip `## FE` and `## QA` entirely

Show filtered task list:
```
📋 BE tasks to implement (<n> total):
  shared (<m> unchecked):
    [ ] Define shared TypeDefs: <TypeName>
    ...
  BE (<n> unchecked):
    [ ] <task 1>
    [ ] <task 2>
    ...

Skipping: FE (<x> tasks), QA (<y> tasks)
```

If no unchecked BE tasks → output:
```
✅ All BE tasks are already checked. Nothing to implement.
```

Ask for confirmation before proceeding:
> "Ready to implement <n> BE tasks. Proceed? (yes / skip shared / be-only)"

### 4. Read contract.md for implementation context

Before implementing, internalize:
- All endpoint definitions (method, path, request, response, error cases)
- Shared types and their field definitions
- BE Implementation Notes

Use this as the source of truth for what each task should produce.

### 5. Implement tasks in order

For each unchecked task in the confirmed list (shared first, then BE):

**a. Announce the task:**
```
🔨 Implementing: <task description>
   ref: <endpoint or type from contract>
   AC: GWT#<n>
```

**b. Implement the code:**
- Follow the contract.md spec exactly for endpoint signatures, request/response shapes, and error codes
- For shared types: create/update type definition files
- For BE endpoints: implement controller → service → (repository if needed) → tests
- Keep each task focused — do not implement adjacent tasks in the same step

**c. Commit immediately after each task:**
```bash
git add <only the files created or modified for this task>
git commit -m "feat(be): <concise description of what was implemented>"
```

> Do NOT use `git add -A` or `git add .` — stage only the specific files for this task to avoid accidentally committing unrelated files.

Commit message rules:
- Prefix: `feat(be):` for new endpoints, `fix(be):` for corrections, `refactor(be):` for restructure
- Keep under 72 chars
- No ticket numbers unless user specifies

**d. Update tasks.md checkbox:**
- Change `- [ ] <task>` to `- [x] <task>` for the completed task
- Commit the tasks.md update together with the implementation commit (same commit)

**e. Continue to next task**

### 6. Handle blockers

If a task cannot be completed (missing context, unclear spec, dependency not ready):

```
⏸️  BLOCKED on: <task description>
Reason: <why>
Options:
  1. Skip this task (mark as [-] blocked)
  2. Provide additional context
  3. Stop here
```

Wait for user input before continuing.

### 7. Push after all tasks complete

```bash
git push
```

If remote not set:
```bash
git push -u origin <branch-name>
```

### 8. Final summary

```
✅ BE implementation complete

📊 Results:
  Implemented : <n> tasks
  Skipped     : <n> tasks
  Blocked     : <n> tasks

📝 Commits made: <n>

Remaining work:
  FE tasks : <n> (share tasks.md with FE team)
  QA tasks : <n> (ready for test planning)

Next steps:
  → Run /openspec-verify-change or /opsx-gh-verify to verify implementation
  → Or continue to /opsx-gh-pr to open a PR
```

---

## Error Handling

- **tasks.md not found**: Run `/plan-engineering-tasks` first
- **contract.md not found**: Run `/contract-from-design` first
- **Uncommitted changes exist**: Ask user to commit or stash before starting
- **Merge conflicts during push**: Show conflict files, do not force push
- **Task ambiguous**: Check contract.md for clarification before asking user
