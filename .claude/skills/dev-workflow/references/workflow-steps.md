# Dev Workflow Reference

Configuration, naming rules, templates and error handling for `/dev-ticket` in the Ethil repo.

---

## Configuration

```
PR_BASE_BRANCH: main
GITHUB_REVIEWERS:
CLICKUP_CHANNEL_ID:
DESIGN_DOC: docs/design/phase-1-backend-design.md
```

- **`PR_BASE_BRANCH`** — the branch PRs target.
- **`GITHUB_REVIEWERS`** — comma-separated GitHub handles for `gh pr create --reviewer`. Blank = no reviewers requested (solo repo). Never request the PR author.
- **`CLICKUP_CHANNEL_ID`** — ClickUp chat channel for PR notifications. Blank = no chat notification. Only used when the ticket came from ClickUp.
- **`DESIGN_DOC`** — the agreed backend design. Milestone IDs (`M0`–`M7`, `T1`–`T3`) come from its roadmap section.

**`docs/` is local only** (gitignored). Plans go to `docs/features/<ticket-slug>/plan.md`, where `<ticket-slug>` is the branch name without its `feat/` / `fix/` / `chore/` prefix. Never stage, commit or force-add anything under `docs/`, and never link to `docs/` files from commits or PRs — they don't exist on GitHub. Describe the relevant decision in words instead.

---

## Ticket sources

`/dev-ticket <arg>` accepts three kinds of input:

| Input | Example | Source of title + description | ClickUp updates |
|---|---|---|---|
| Milestone ID | `M1`, `T2` | The milestone's row in the design doc roadmap, plus every design-doc section it relies on | No |
| ClickUp task ID | `86d20hk2g` | `clickup_get_task` | Yes |
| Free text | `"add locations endpoint"` | The text itself | No |

Detection: matches `^[MT]\d+$` (case-insensitive) → milestone. Matches `^[a-z0-9]{7,12}$` and `clickup_get_task` succeeds → ClickUp. Anything else → free text.

`TICKET_ID` = milestone ID, ClickUp ID, or a short slug of the free text.

---

## Branch naming

| Step | Rule |
|---|---|
| 1 | Type prefix: `feat/` for features, `fix/` for bug fixes, `chore/` for cleanup / tooling (e.g. M0) |
| 2 | Milestone tickets start the slug with the ID: `feat/m1-catalogue-template` |
| 3 | Lowercase, spaces and special characters → `-`, no leading/trailing `-` |
| 4 | Max 50 characters, cut at a word boundary |
| 5 | Name already exists → append `-<TICKET_ID>` (ClickUp) or `-2`, `-3`… |

| Ticket | Branch |
|---|---|
| M0 Foundation | `chore/m0-foundation` |
| M1 Catalogue & template | `feat/m1-catalogue-template` |
| M3 Budgets | `feat/m3-budgets` |
| "Fix total when section skipped" | `fix/total-when-section-skipped` |

---

## Commit format

Conventional commits. Type matches the branch prefix.

```
<type>(<scope>): <summary in imperative mood, ≤ 72 chars>

<optional body: what and why, wrapped at 72>

Refs: <milestone ID | ClickUp task URL>
Co-Authored-By: <the attribution line from the current session's instructions>
```

Use the `Co-Authored-By` line given in the session's attribution instructions — do not hardcode a model name here.

**Scopes** — pick by the primary area changed:

| Area | Scope |
|---|---|
| Auth, refresh tokens, `auth.middleware.ts` | `auth` |
| Budgets, budget calculator, side filter | `budget` |
| Catalogue items, categories | `catalogue` |
| System / personal templates | `template` |
| Locations | `location` |
| Price references, suggestions | `price` |
| Share links, export summary | `share` |
| Expense tracker (actuals, payments) | `tracker` |
| Seed scripts | `seed` |
| Config, env, Swagger, `index.ts` | `config` |
| Shared utilities, error handling, logging | `core` |
| Tests only | `test` |
| Docs only | `docs` |

Example:
```
feat(catalogue): add public catalogue and category read endpoints

Refs: M1
```

---

## Quality gates

Run in this order. A gate whose tool is not set up yet is **skipped and reported**, never silently passed.

| Gate | Command | Exists when | Fix attempts |
|---|---|---|---|
| Types | `npx tsc --noEmit` | always | 2 |
| Tests | `npm test` | `package.json` test script runs Jest (not the placeholder `exit 1`) | 3 |
| Format | `npm run format` | `format` script exists | — (just re-stage) |

Testing is set up in M0. Before that, TDD steps (red / green) are skipped and the summary says so.

---

## PR body template

```markdown
<2–3 sentences in plain English: what this PR does and why.>

## Ticket

<Milestone ID + name | ClickUp task link | free-text request>

## Changes

| File | Change |
|---|---|
| `<file>` | <what changed> |

## Design doc

<Summarise in words the design decisions this implements (the design doc is local, so don't link it). Note any deviation and why — or "No deviations.">

## Checks

- [ ] `npx tsc --noEmit` passes
- [ ] `npm test` passes <or: "not set up yet (before M0)">
- [ ] New logic has tests
- [ ] Code review: no blocking issues

## Risk

**Level:** Low / Medium / High — <what could break and how it was mitigated>

---

<PR attribution line from the current session's instructions>
```

---

## ClickUp templates (ClickUp tickets only)

**Task comment — success**
```
🚀 PR ready for review

<same 2–3 sentence description as the PR>

Branch: `<BRANCH_NAME>`
PR: <PR_URL>
Checks: types ✅ · tests ✅/skipped · review ✅
```

**Chat message — success** (only if `CLICKUP_CHANNEL_ID` is set)
```
🔔 New PR: <TASK_NAME>
Task: <TASK_URL>
PR: <PR_URL>
```

**Task comment — failure**
```
🚨 /dev-ticket stopped

Failed at: Step <N> — <step name>
Error: <message>
Next: <what the developer should do>
```

ClickUp comment or chat failures are logged as warnings and never stop the workflow.

---

## Error handling

| Situation | Action |
|---|---|
| ClickUp task not found | Treat the argument as free text only if the user confirms; otherwise stop. |
| Milestone ID not in design doc | List the milestones that exist and stop. |
| Dirty working tree | List the dirty files and stop. Never stash or discard the user's changes. |
| Branch exists | Append suffix (see branch naming) and continue. |
| Gate still failing after its fix attempts | Report the output and stop. |
| Code review blocking after 2 fix rounds | List each issue with `file:line` and stop. Do not commit. |
| Pre-commit hook fails | Fix, re-stage, make a **new** commit. Never `--amend`, never `--no-verify`. |
| Push rejected | Report and stop. Never force-push. |
| `gh` not installed / not authenticated | Show the manual `gh pr create` command and stop (branch stays pushed). |
