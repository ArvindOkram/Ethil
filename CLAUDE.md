# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Ethil — a Node.js/TypeScript + Express + MongoDB (Mongoose) backend for calculating wedding budgets. The `package.json` `name` field (`personalized-horoscope`) and Swagger title are leftover from a template and do not reflect the actual domain.

## Commands

- `npm run start:dev` — run the API with `ts-node`, loading env from `.env.local` via `dotenv-cli`. There is no `start` script; dev is the primary entrypoint.
- `npm run build` — compile TypeScript to `dist/` via `tsc`.
- No test runner or linter is configured (`npm test` intentionally exits 1). `npx tsc --noEmit` is the only static check.

Environment: `index.ts` additionally calls `dotenv.config({ path: '.env.' + process.env.NODE_ENV })`, so both `.env.local` (loaded by `dotenv-cli`) and `.env.<NODE_ENV>` may apply. `MONGO_URL` and `JWT_SECRET` must be set; `PORT` defaults to 3000.

## Architecture

Layered request flow — keep new features in the same shape:

```
routers/  →  middlewares/  →  controllers/  →  services/  →  repositories/  →  schema/ (Mongoose models)
```

- **routers/** mount under paths declared in `src/index.ts` (`/auth`, `/vendors`, `/categories`). Auth-protected routes pass `authenticate` from `middlewares/auth.middleware.ts` before the controller.
- **controllers/** only translate HTTP ↔ service calls and map errors to status codes. They import from `commons/enums/http-status.enum.ts`.
- **services/** hold business logic and call repositories. They throw `Error` with a message; controllers currently collapse everything to 500 — when adding validation errors prefer extending this rather than leaking Mongoose errors.
- **repositories/** are the only layer that imports from `schema/`. They return `.lean()` plain objects by default.
- **schema/** are Mongoose models with `timestamps: true`. `Vendor.category` refs `Category`; `EstimateHistory.items[].{itemId,vendorId}` ref `Item`/`Vendor`. Repositories validate ObjectIds with `Types.ObjectId.isValid` before querying.
- **Partially wired features:** `services/estimate.service.ts` (validates vendors, then saves an `EstimateHistory`) has no controller or router yet, and `schema/item.schema.ts` has no repository. `middlewares/rate-limiter.middleware.ts` (in-memory, 5 req/min per IP) exists but is not mounted on any route. Wiring these up means adding the missing layers in the shape above and a mount in `src/index.ts`.
- **commons/interface/** holds DTOs/domain interfaces; **commons/enums/** holds shared enums. **models/request** and **models/response** hold request/response shapes per feature.

## Design principles

Follow low-level design principles in all new and changed code:

- **SOLID:**
  - Each layer and module has one responsibility. Controllers only handle HTTP, services hold logic, repositories handle data access.
  - Extend behaviour through new modules rather than editing unrelated ones.
  - Depend on the repository and service interfaces, not on Mongoose details, above the repository layer.
- **DRY:** extract shared logic (ObjectId validation, error-to-status mapping, logging) into `utilities/` or `commons/` instead of copying it between files.
- **YAGNI:** build only what the current feature needs. Don't add speculative abstractions, config options or endpoints.

## Conventions in this codebase

- Two module-export styles coexist: auth/vendor repo + auth service use `export default { ... }` objects; category + vendor controllers use named exports. Match the style of the file you are editing rather than unifying.
- Error logs must use this format:
  ```ts
  console.error(`Error at [<fileName> :: <functionName>] ${randomUUID()}, ${JSON.stringify({ error: { message: err.message, stack: err.stack }, ...details })}`);
  ```
  - `<fileName>` is the source file without its extension, for example `vendor.service`. `<functionName>` is the function that failed.
  - The unique id comes from `crypto.randomUUID()`, one per log entry, so a single occurrence can be found in the logs.
  - Put the error and any useful context (ids, inputs) in the JSON. Serialize `message` and `stack` explicitly, because `JSON.stringify(err)` on an `Error` gives `{}`.
  - Older logs use `Error at [<Layer> :: <method>], err: ${err}` or ad-hoc formats. Convert them when you touch that code.
- Two bcrypt libraries are installed (`bcrypt` and `bcryptjs`). `utilities/auth.util.ts` uses `bcryptjs` (hashing) while `services/auth.service.ts` uses `bcrypt` (compare). They are compatible at the hash level, but pick one deliberately if touching this code.
- Swagger is mounted at `/api-docs` but `swagger.config.ts` scans `./src/routes/**/*.ts` while actual routers live in `./src/routers/` — JSDoc annotations on current routes will not be picked up until this glob is fixed.
- `JWT_SECRET` falls back to a hardcoded value in both `auth.middleware.ts` and `auth.util.ts` if the env var is missing — do not rely on this in any new code; require the env var explicitly.
- Filename typo `vendor.respository.ts` (not `repository`) is load-bearing — existing imports depend on it. Fix import sites together if renaming.
- `index.ts` imports `dotenv`, which is not a direct dependency in `package.json`. It currently resolves transitively through `dotenv-cli`.
- `joi` is installed but not used yet. It's the natural choice for request validation.
- Product requirements for the MVP (Meitei wedding budget) are in `docs/prd/`. The agreed backend design (decisions, data model, API, roadmap) is in `docs/design/phase-1-backend-design.md` — follow it for new work.

## Docs and plans (local only)

`docs/` is gitignored: PRD, designs, plans, research and diagrams stay on this machine and are never committed or pushed. Never `git add -f` anything under `docs/`, and don't link to `docs/` files from commits or PRs — describe the decision in words instead.

All planning goes into `docs/` and nowhere else (not `.claude/plans/`, not the repo root):

```
docs/
├─ prd/        PRD source documents (.doc, .pdf)
├─ design/     agreed designs — phase-1-backend-design.md is the source of truth
├─ diagrams/   cross-feature diagrams (.excalidraw) + their generator scripts
├─ research/   domain research and raw data (rituals, Manipur prices)
└─ features/<ticket-slug>/   one folder per ticket: plan.md, README.md (feature doc), feature diagrams (e.g. sequence flows)
```

`<ticket-slug>` is the branch name without its `feat/` / `fix/` / `chore/` prefix, e.g. `features/m1-catalogue-template/`. `docs/README.md` indexes the folder — update it when adding a shared file.
- The commented-out `horoscopeRouter` line in `index.ts` is residue from the template; ignore it.

## Claude tooling (`.claude/`)

| Kind | Name | Use |
|---|---|---|
| Command | `/dev-ticket <M1 \| clickup-id \| "text">` | Plan → approve → implement → gates → review → commit → PR, with approval gates |
| Command | `/test <file>[:<lines>]` | Write / extend Jest unit tests under `tests/unit/` (needs Jest from M0) |
| Command | `/audit` | Read-only dependency audit with a prioritised fix list |
| Command | `/document-feature [clickup-doc-url]` | Feature doc to `docs/features/<ticket-slug>/README.md` or a ClickUp doc |
| Agent | `backend-architect` | Design and plan review against the design doc (read-only) |
| Agent | `code-reviewer` | Diff review: ownership, money, security, project rules |
| Agent | `debugger` | Reproduce → root cause → minimal fix → verify |
| Skill | `lld` | How to write code here: layers, errors, types, naming, SOLID / DRY / YAGNI |
| Skill | `dev-workflow` | Branch, commit, gate, PR and ClickUp conventions (config in its `references/`) |
| Skill | `excalidraw-diagram-generator` | Diagrams — save shared ones in `docs/diagrams/`, feature ones in `docs/features/<ticket-slug>/` |

Implementation plans from `/dev-ticket` are saved in `docs/features/<ticket-slug>/plan.md`.
