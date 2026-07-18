---
name: draft-blog-post
description: Create a factual draft Perkins Lab blog post about a project, feature, repair, or technical journey. Use when the user asks to draft a blog post or writeup from work just completed, especially when they request a three-act account of the journey, setbacks, decisions, and result. Inspect the source project for evidence, then write an unpublished Astro Markdown draft in the perkinslab-site repository.
---

# Draft a blog post

Turn completed work into a grounded story and save it as an unpublished Perkins Lab writeup.

## Interpret the request

- Treat the current workspace as the source project unless the user identifies another source.
- Treat the text following the skill invocation as the topic and any requested angle.
- Default to a three-act journey when the user does not request another structure.
- Locate the destination site in this order: a path supplied by the user, `PERKINSLAB_SITE_DIR`, then `~/perkinslab-site`.
- Confirm that the destination contains `src/content/writeups/` and an Astro content schema before writing. If it cannot be found, stop and ask for the path.
- Request any required permission before writing outside the active workspace.
- Read `docs/editorial-guide.md` in the destination site and treat it as the authority for voice, structure, length, and editorial quality. If it is absent, follow the fallback guidance in this skill.

## Gather evidence

Inspect the source project's relevant files, documentation, current diff, and focused commit history. Use issue or pull-request context when it is locally available or the user explicitly provides or authorizes access to it.

Read two or three existing Perkins Lab writeups to understand Tony's voice, pacing, and formatting. Prefer published posts over drafts as style references. Do not copy their phrasing.

Build a private fact outline covering:

- the original need or tension;
- the first approach or important assumption;
- setbacks, discoveries, and consequential decisions;
- the completed result and how it works;
- lessons, limitations, and honest next steps.

Never invent chronology, motivations, measurements, quotes, failures, or outcomes. When an important human detail is unavailable, either write around it or insert a concise marker such as `[Tony: what made this the turning point?]`.

## Shape the narrative

State one controlling idea before outlining: what should the reader remember after the post? Keep only material that develops or supports that idea.

Choose the structure that fits the material:

- **Journey** — setup, complication, resolution. Use this by default for project and feature stories.
- **Technical explainer** — problem, mechanism, tradeoffs, application. Use when understanding the system matters more than chronology.
- **Postmortem** — symptom, investigation, root cause, repair, prevention. Use for failures and debugging stories.

For the default journey, use this three-act arc:

1. **Act I — The setup:** Establish the real problem, constraint, and initial direction. Give the reader a reason to care.
2. **Act II — The work:** Show the messy middle through specific attempts, setbacks, tradeoffs, and the decision that changed the trajectory.
3. **Act III — The resolution:** Explain what was completed, how the result differs from the starting point, and what the journey taught.

Write in a direct, reflective, technically credible voice. Make the piece understandable without flattening the engineering details. Prefer concrete scenes and decisions over a feature inventory. Avoid generic AI-writing habits: inflated claims, canned hooks, false drama, repetitive summaries, and excessive em dashes.

Use descriptive section headings rather than literally naming sections `Act I`, `Act II`, and `Act III`, unless the user asks for those labels.

Aim for 900–1,600 words unless the evidence or user asks for a different length. Do not pad a thin story or compress away the decisions that make a substantial story useful.

Open with a concrete failure, realization, or constraint rather than general project background. End with a reusable lesson, changed understanding, or honest unresolved edge rather than a generic summary.

## Create the Astro draft

Create one kebab-case Markdown file at `src/content/writeups/<slug>.md` in the destination site. Do not overwrite an existing file; choose a distinct slug or ask the user when the collision is meaningful.

Use frontmatter compatible with the site's current content schema. Unless the schema has changed, use:

```yaml
---
title: "<title>"
description: "<one-sentence description>"
date: "<current date in the format used by existing writeups>"
draft: true
---
```

Keep `draft: true`. Do not publish, deploy, commit, push, or change listing and RSS filters.

## Verify and hand off

- Re-read the draft against the evidence outline and remove unsupported claims.
- Run an editorial pass that checks the controlling idea, opening tension, narrative movement, technical clarity, and ending. Remove feature-list passages and details that do not serve the story.
- Check that the title, description, date, filename, and `draft: true` are valid.
- Run the site's existing build or content-validation command from the destination repository.
- If verification fails, fix only problems caused by the new draft; otherwise report the unrelated failure clearly.
- Report the created file, the validation result, and any `[Tony: ...]` markers that still need input.
