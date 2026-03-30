---
name: fetch-design-docs
description: Shared document fetch protocol used by contract-from-design, plan-engineering-tasks, and apply-backend-from-contract. Resolves and fetches documents from local path, GitHub, GitLab, or Google Drive.
---

Shared fetch protocol for design documents. Not invoked directly — referenced by other skills.

## Resolve document source

If no arguments provided, ask the user:

> "Where are your design documents? You can provide:
> - **Local path**: single file or folder (auto-resolves feature-brief.md / design-spec.md / design.md)
> - **GitHub**: file blob URL
> - **GitLab**: file blob URL
> - **Google Drive**: shared doc link (must be set to 'Anyone with link can view')"

If a single folder is provided, auto-resolve as `<folder>/feature-brief.md`, `<folder>/design-spec.md`, `<folder>/design.md`.

## Fetch method by source type

**Local path:**
- Read the file directly using the Read tool.

**GitHub URL** (`github.com` in URL):
- Convert blob URL to raw: replace `/blob/` with `/raw/`
- Fetch raw URL directly, or use: `gh api repos/<owner>/<repo>/contents/<path> --jq '.content' | base64 -d`

**GitLab URL** (private IP or `gitlab` in URL):
- Extract project path and file path from URL
- Fetch via API:
  ```bash
  curl -s "http://<host>/api/v4/projects/<url-encoded-path>/repository/files/<url-encoded-filepath>/raw?ref=<branch>" \
    -H "PRIVATE-TOKEN: $GITLAB_TOKEN"
  ```
- If `$GITLAB_TOKEN` is not set, stop and show: `$env:GITLAB_TOKEN = 'glpat-xxx'`

**Google Drive** (`docs.google.com` in URL):
- Extract doc ID from URL
- Fetch as plain text:
  ```bash
  curl -L "https://docs.google.com/document/d/<doc-id>/export?format=txt"
  ```
- Link must be public/anyone-with-link. If private, explain how to change sharing settings.

## Error handling

- **File not found locally**: List missing files, suggest locations.
- **GitLab token not set**: Show exact PowerShell command to set it.
- **Google Drive link private**: Explain sharing settings change required.
- **Any fetch fails**: Stop and report which document failed and why before continuing.
