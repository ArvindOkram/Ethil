---
name: lld
description: Low-level design rules for writing Ethil backend code (Express + TypeScript + Mongoose) — layer boundaries, SOLID / DRY / YAGNI applied to this repo, TypeScript patterns, error handling and logging, naming. Use before writing or refactoring any module in src/, when deciding where code belongs or whether to abstract, and when reviewing a design.
---

# LLD — Ethil backend

How to write code in `src/` so it stays consistent, testable and fast. `CLAUDE.md` overrides this skill; the design doc (`docs/design/phase-1-backend-design.md`) defines *what* to build, this skill defines *how*.

## References

| Read | When |
|---|---|
| [layer-architecture.md](references/layer-architecture.md) | Adding a route, controller, service, repository or schema; deciding where code goes |
| [error-handling.md](references/error-handling.md) | Throwing, catching, status codes, the log format |
| [typescript-patterns.md](references/typescript-patterns.md) | Types for requests, documents, enums, money; avoiding `any` |
| [solid.md](references/solid.md) | Splitting modules, adding behaviour without rewriting it |
| [dry-yagni.md](references/dry-yagni.md) | Deciding whether to extract, generalise or build something now |
| [naming-conventions.md](references/naming-conventions.md) | File, function, type, enum, field and log naming |

## The rules that matter most

1. **Layers:** `router → middleware → controller → service → repository → schema`. Only repositories import `schema/`. Services never import `express`.
2. **Ownership in the query:** user-owned data is always fetched with `{ _id, ownerId }`.
3. **Validate at the edge:** Joi validates every body, query and path param before the controller. Nothing from `req` reaches Mongoose unvalidated.
4. **Money is integer paise.** The server recalculates every total; clients never send totals.
5. **Typed errors:** services throw `AppError` with a status and code; one error middleware turns them into responses. Unknown errors → 500 with a generic message.
6. **Log format** from `CLAUDE.md`: `Error at [<file> :: <function>] <uuid>, <json>` — never log passwords, tokens or secrets.
7. **Pure logic stays pure:** the budget calculator has no I/O so it is trivially testable and can be mirrored in React.
8. **YAGNI:** build for the current milestone. Tracker, anonId, Extracto and vendors are later.
9. **Match the file you're editing:** existing export style, existing naming — don't mix styles within a file.

## Decision flow

```
New code
 ├─ Is there an existing pattern for this in src/?  → follow it (consistency beats taste)
 ├─ Which layer owns it?                            → layer-architecture.md
 ├─ Same logic a 3rd time?                          → extract to utilities/ or commons/
 └─ Adding flexibility nobody asked for?            → don't
```
