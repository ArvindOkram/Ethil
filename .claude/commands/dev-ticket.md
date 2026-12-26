---
name: dev-ticket
description: Take one ticket from plan to pull request — a design-doc milestone (e.g. M1), a ClickUp task ID, or a short free-text request. Branches, plans (with approval), reviews the plan architecturally, writes tests first when Jest is set up, implements, runs quality gates and code review, commits, pushes and opens a PR after approval.
allowed-tools: Bash, Read, Write, Edit, Glob, Grep, Agent, mcp__claude_ai_ClickUp__clickup_get_task, mcp__claude_ai_ClickUp__clickup_create_task_comment, mcp__claude_ai_ClickUp__clickup_send_chat_message
argument-hint: "<milestone-id | clickup-task-id | \"free text\">"
---

Run the development workflow for: **$ARGUMENTS**

Read `.claude/skills/dev-workflow/references/workflow-steps.md` first. It holds the configuration, naming rules, templates and error handling this command relies on. `CLAUDE.md` overrides everything else; the design doc (`DESIGN_DOC`) comes second.

There are four approval gates (plan, revised plan, commit, PR). At each one, stop and wait for the user to say yes. Never write code before the plan is approved, never commit before the commit gate, never open a PR before the PR gate.

If `$ARGUMENTS` is empty, list the roadmap milestones from the design doc with their status (done if a merged branch or commit `Refs:` it, otherwise open) and ask which to run.

---

## Step 1 — Resolve the ticket

Detect the input type as described under **Ticket sources** in the reference.

- **Milestone:** read the design doc. Take the milestone's roadmap row as the scope, and read every section it depends on (decisions, data model, calculations, API rows). Set `TICKET_TITLE` = "M1 Catalogue & template" style.
- **ClickUp:** call `clickup_get_task`. Store `TASK_NAME`, `TASK_URL`, description. Set `CLICKUP = true`.
- **Free text:** use it as title and description.

If the scope is ambiguous (e.g. free text that could mean several things), ask one clarifying question before going on.

## Step 2 — Check git state

```bash
git status --porcelain
git branch --show-current
```

If the working tree is dirty, list the files and stop. Do not stash, reset or discard anything. Record `ORIGINAL_BRANCH`.

## Step 3 — Create the branch

Derive `BRANCH_NAME` from the naming rules, check for collisions with `git branch -a --list "*<slug>*"`, then:

```bash
git checkout -b <BRANCH_NAME>
```

## Step 4 — Plan

Explore the code the ticket touches (use the `Explore` agent if more than ~10 files are involved). Then write the plan:

```markdown
# Plan: <TICKET_TITLE>

Ticket: <milestone / ClickUp URL / free text>
Branch: <BRANCH_NAME>

## Scope
What is in and — explicitly — what is out (with the milestone it belongs to).

## Design doc alignment
Decisions and sections this implements (e.g. D7, §5.7). Any deviation and why.

## Files
| File | New / changed / deleted | What |
|---|---|---|

## Functions and endpoints
- `functionName()` in `file.ts` — purpose, inputs, output, errors thrown

## Data
Schemas, indexes, seed data, migrations (if any).

## Tests
- `describe("…")` → `it("should … when …")` cases, by file

## Risks
Edge cases, breaking changes, follow-ups.
```

Save it to `docs/features/<ticket-slug>/plan.md` and show it.

### Gate 1 — Plan approval

> 📋 Plan saved to `docs/features/<ticket-slug>/plan.md`. Reply **yes** to continue, or tell me what to change.

On change requests: update the plan, show it again, wait again. On "no": stop and leave the branch and plan in place.

## Step 5 — Architecture review

Run the `backend-architect` agent with the plan text and the design doc path. Ask for: PASS or FAIL; concerns with concrete fixes; the full revised plan only if something must change.

- **PASS:** say so in one line and continue to Step 6.
- **FAIL:** update the plan file, show what changed and the revised plan.

### Gate 2 — Revised plan approval (only after FAIL)

Same as Gate 1.

## Step 6 — Tests first (red)

Only if Jest is set up (see **Quality gates** in the reference). Otherwise skip to Step 7 and note "tests not set up" for the summary.

Write the tests from the plan following `.claude/commands/test.md` conventions. Run `npm test`: the new tests must fail, existing tests must still pass.

## Step 7 — Implement (green)

Implement the plan. Keep to its scope — anything extra goes in the summary as a follow-up, not in the code. Follow `CLAUDE.md` and the `lld` skill. Track every created, changed or deleted file in `CHANGED_FILES`.

## Step 8 — Quality gates

Run the gates in the reference's order with its fix-attempt limits. Stop with the output if a gate still fails.

## Step 9 — Code review

Run the `code-reviewer` agent on `CHANGED_FILES` (tell it the base branch so it can diff). If it reports CRITICAL or HIGH findings, fix them, re-run the gates, and review again — at most 2 rounds. Still blocking → list each finding with `file:line` and stop.

## Step 10 — Commit

Stage explicit paths only, and never anything under `docs/` (local-only, gitignored — the plan stays out of git):

```bash
git add <each path in CHANGED_FILES>
git diff --staged --stat
```

### Gate 3 — Commit approval

Show the staged stat, the commit message (format in the reference), and any skipped gates. Wait for yes. Then commit with a heredoc message. On a hook failure: fix, re-stage, new commit — never `--amend` or `--no-verify`.

## Step 11 — Push

```bash
git push -u origin <BRANCH_NAME>
```

Never force-push. On rejection, report and stop.

### Gate 4 — PR approval

Show branch, base, last commit, gate results and the PR title. Wait for yes. On no: print the manual `gh pr create` command and stop.

## Step 12 — Open the PR

```bash
gh pr create --base <PR_BASE_BRANCH> --title "<type>(<scope>): <summary>" [--reviewer <GITHUB_REVIEWERS>] --body "$(cat <<'EOF'
<PR body from the reference template>
EOF
)"
```

Omit `--reviewer` when `GITHUB_REVIEWERS` is blank. Never merge the PR.

## Step 13 — Notify (ClickUp tickets only)

Post the success task comment; send the chat message if `CLICKUP_CHANNEL_ID` is set. Failures here are warnings only.

## Step 14 — Summary

```
✅ <TICKET_TITLE>
Branch: <BRANCH_NAME> → PR <PR_URL>
Checks: types ✅ · tests ✅ / skipped (not set up) · review ✅
Files: <n> changed
Follow-ups: <anything deferred, or "none">
```

If the ticket was a milestone, also say which milestone the roadmap lists next.

---

On any stop after Step 1: say which step failed, why, and what the user should do next. For ClickUp tickets also post the failure comment from the reference.
