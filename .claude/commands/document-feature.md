---
name: document-feature
description: Document a finished or in-progress Ethil feature from its git changes — for the team (plain-language summary) and for developers (endpoints, data, flow). Writes to docs/features/<ticket-slug>/README.md by default, or to a ClickUp doc when given its URL.
allowed-tools: Bash, Read, Write, Edit, Glob, Grep, Agent, mcp__claude_ai_ClickUp__clickup_list_document_pages, mcp__claude_ai_ClickUp__clickup_get_document_pages, mcp__claude_ai_ClickUp__clickup_create_document_page, mcp__claude_ai_ClickUp__clickup_update_document_page
argument-hint: "[clickup-doc-url] [feature name]"
---

Document the current feature. Arguments: **$ARGUMENTS**

## Step 1 — Where to write

- Argument contains a ClickUp doc URL (`https://app.clickup.com/<workspace>/v/dc/<doc-id>[/<page-id>]`) → write there. Extract `DOC_ID` and optional `PAGE_ID`.
- Otherwise → write `docs/features/<ticket-slug>/README.md` (local only — `docs/` is gitignored). `<ticket-slug>` is the branch name without its `feat/` / `fix/` / `chore/` prefix.

Any remaining text is the feature name. If none, derive it from the branch name or commits.

## Step 2 — What changed

```bash
git branch --show-current
git diff --name-status main...HEAD
git log --oneline main..HEAD
```

If on `main` or the diff is empty, ask which feature, files or commit range to document instead.

## Step 3 — Understand it

Read the changed files (use the `Explore` agent if more than ~10). Also read `docs/design/phase-1-backend-design.md` for the decisions behind the feature — the doc should link to them rather than repeat them.

Collect: endpoints (method, path, auth level, request and response shape), collections and fields touched, indexes, seed data, env vars, business rules (calculations, side filter, ownership), tests, and known limits.

## Step 4 — Write it

```markdown
# <Feature name>

> Branch: `<branch>` · Status: In progress | Done · Updated: <date>
> Design: <links to design-doc sections, e.g. §4 Side filter, D13>

## In plain words
- **What it does:** <1–2 sentences anyone can follow>
- **Who sees it:** <families planning a wedding / shared-link viewers / internal ops>
- **What changes for them:** <visible behaviour, or "nothing visible — internal">

## How it works
1. <step-by-step flow from the request to the stored data>

## API
| Method & path | Auth | Purpose |
|---|---|---|

Request / response examples for the main endpoints (amounts in paise).

## Data
| Collection | Fields / indexes added or changed |
|---|---|

## Configuration
<New env vars or seed steps, or "None">

## Tests
<Spec files and the main cases covered>

## Limits and follow-ups
<Known gaps, deviations from the design doc, next milestone>
```

Drop sections that don't apply. Never include real phone numbers, passwords, tokens or `.env` values.

## Step 5 — Save

- **Repo:** write the file. If it already exists, update the sections that changed rather than duplicating them.
- **ClickUp:** list the doc's pages. With `PAGE_ID`, read that page and append below a `---` separator; otherwise create a new page named after the feature (`content_format: text/md`).

## Step 6 — Report

Where it was written, which sections, and how many files were analysed.
