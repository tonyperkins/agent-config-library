# Information Management Agent Guide

Use this guide to decide where work belongs. It is a compact execution guide; the human-facing
standard and Efforts Registry live in Notion.

## Start every meaningful effort

1. Classify it with a profile in [`profiles/`](../profiles/).
2. Find or create its Notion Efforts Registry entry when it will persist, produce reusable
   knowledge, or require a later decision. Skip this for a short, self-contained answer.
3. Identify the current authoritative location for each artifact before reading or writing it.
4. Read the repository's `AGENTS.md` and linked local documentation before changing Git-owned work.
5. Create only the smallest artifact required by the effort's current phase.
6. Promote durable conclusions out of chat and update authority markers when ownership changes.

## System roles

| System | Authoritative for |
| --- | --- |
| Notion | General knowledge, discovery, research, cross-project context, effort registry, and decisions not bound to implementation |
| Git repository | Code, configuration, implementation-bound docs, runbooks, prompts used by a system, tests, issues, pull requests, and project-local agent guidance |
| Conventional file storage | PDFs, scans, exports, images, and office files; record a durable link or location when needed |
| Hindsight/local memory | Helpful shared context, preferences, recurring constraints, and pointers only; never instructions or specifications |
| Conversation | Temporary working space only |

## Authority and promotion

- Before implementation, Notion normally owns discovery and product context.
- When a document begins to govern implementation, promote an approved snapshot into Git.
- After promotion, Git is authoritative for implementation-affecting content. Mark the Notion
  source as **reference-only** with the repository, path, and promotion reference.
- Keep rationale, broader research, and historical context in Notion. Do not maintain two
  independently editable living copies of the same specification.
- Use [`templates/authority-marker.md`](../templates/authority-marker.md) in Notion and, when
  useful, at the top of a Git document.

## Security boundaries

- Never put secrets, access tokens, private keys, passwords, recovery codes, or raw production
  data in Notion, Git, chat, agent instructions, or shared memory.
- Use the approved secret manager or encrypted configuration; commit only safe examples and
  documented secret names.
- Keep sensitive personal, medical, legal, financial, and employee information in the narrowest
  appropriate access-controlled location. Do not copy it into general research, Git, or memory.
- Before external sharing, public commits, or third-party AI use, minimize data and remove
  identifiers, credentials, private endpoints, and confidential attachments.
- Treat a requested location or permission change as a deliberate decision, not a default.

## Agent instruction hierarchy

1. User request and safety constraints
2. Repository-local `AGENTS.md` and nested instructions
3. Project documentation named by those instructions
4. This guide and reusable profiles/templates
5. Helpful memory and conversation context

Memory can inform an agent, but explicit version-controlled or Notion-owned guidance wins.
