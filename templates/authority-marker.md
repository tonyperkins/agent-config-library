# Authority marker

Place this near the top of a Notion page when its implementation content has moved to Git.

```yaml
authority:
  system: github
  repository: owner/repository
  path: docs/example.md
  promoted_on: YYYY-MM-DD
  reference: pull-request-or-commit-url
  notion_status: reference-only
```

Suggested human banner:

> **Implementation source of truth: Git** — Do not edit the promoted content here. Update
> `[repository/path]` instead. This page preserves discovery context and links to the canonical file.

Use `system: notion` while discovery is authoritative. If only a section was promoted, name that
section's scope explicitly rather than labeling the entire page reference-only.
