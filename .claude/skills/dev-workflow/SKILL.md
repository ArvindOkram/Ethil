---
name: dev-workflow
description: Use whenever running or changing the /dev-ticket workflow in the Ethil repo, or when you need Ethil's branch naming, conventional-commit scopes, quality gates, PR body template, or ClickUp notification templates — including for a manual commit or PR outside /dev-ticket.
---

# Dev Workflow (Ethil)

Conventions for taking a ticket from idea to PR in this repo. `/dev-ticket` follows them step by step; use them too for any manual branch, commit or PR.

All configuration values, templates and error rules live in [`references/workflow-steps.md`](references/workflow-steps.md). Read it before running the workflow.

## At a glance

| Topic | Rule |
|---|---|
| Ticket input | Design-doc milestone (`M1`), ClickUp task ID, or free text |
| Source of truth | `CLAUDE.md` first, then `docs/design/phase-1-backend-design.md` |
| Branch | `feat/` · `fix/` · `chore/` + slug; milestones start the slug with the ID (`feat/m1-catalogue-template`) |
| Commit | `<type>(<scope>): <summary>` + `Refs:` line + session attribution line |
| Staging | Explicit paths only — never `git add .` or `-A`, never anything under `docs/` |
| Docs and plans | Local only in `docs/` (gitignored); plans in `docs/features/<ticket-slug>/plan.md`; never linked from PRs |
| Gates | `npx tsc --noEmit` → `npm test` → `npm run format`; missing tools are skipped and reported |
| Review | `code-reviewer` agent on the diff before commit; blocking issues stop the workflow |
| Base branch | `main` |
| Never | force-push, `--amend` after a hook failure, `--no-verify`, merge the PR |

## Approval gates

The workflow pauses for an explicit "yes" at:

1. **Plan** — after the plan is written to `docs/features/<ticket-slug>/plan.md`.
2. **Revised plan** — only if the `backend-architect` review changed it.
3. **Commit** — shows the staged diff summary and commit message.
4. **PR** — after push, before `gh pr create`.

Everything between gates runs without asking.
