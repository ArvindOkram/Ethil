# Error Handling — Ethil

Target pattern for new and touched code. Existing controllers still collapse everything to 500; convert them when you touch them.

## Response shape

From the design doc (§7):

```json
{ "error": { "code": "BUDGET_NOT_FOUND", "message": "Budget not found", "details": [] } }
```

| Status | When | Code examples |
|---|---|---|
| 400 | Joi validation failed, invalid state transition | `VALIDATION_FAILED` |
| 401 | No / invalid / expired access token; bad login | `UNAUTHORIZED`, `INVALID_CREDENTIALS` |
| 404 | Resource missing **or owned by someone else** | `BUDGET_NOT_FOUND`, `SHARE_NOT_FOUND` |
| 409 | Version mismatch, duplicate phone | `VERSION_CONFLICT`, `PHONE_TAKEN` |
| 500 | Anything unexpected | `INTERNAL_ERROR` — generic message only |

Never put `err.message` from an unknown error, a stack, or a Mongoose error into a response.

## AppError

```typescript
// src/commons/errors/app-error.ts
export class AppError extends Error {
  constructor(
    public readonly status: HttpStatusCode,
    public readonly code: string,
    message: string,
    public readonly details?: unknown,
  ) {
    super(message);
  }
}
```

Services throw it for expected failures:

```typescript
const budget = await budgetRepository.findOwnedById(budgetId, ownerId);
if (!budget) throw new AppError(HttpStatusCode.NOT_FOUND, "BUDGET_NOT_FOUND", "Budget not found");
```

## Who does what

| Layer | Does |
|---|---|
| validate middleware | Rejects bad input with 400 + Joi details (field paths, messages) |
| controller | `try { … } catch (err) { next(err) }` — no mapping logic |
| service | Throws `AppError` for business failures; lets unexpected errors propagate |
| repository | Returns `null` for "not found"; lets driver errors propagate |
| error middleware | `AppError` → its status and body; anything else → log + 500 |

Don't catch an error you can't handle. A `catch` that only logs and rethrows adds noise — log once, at the error middleware, unless the inner layer has context (ids, inputs) the middleware won't have.

## The log format (from CLAUDE.md)

```typescript
import { randomUUID } from "crypto";

console.error(
  `Error at [budget.service :: updateBudget] ${randomUUID()}, ${JSON.stringify({
    error: { message: err.message, stack: err.stack },
    budgetId,
    ownerId,
  })}`,
);
```

- `<fileName>` without extension, `<functionName>` that failed.
- One UUID per log entry so a single occurrence can be found.
- Serialize `message` and `stack` explicitly — `JSON.stringify(err)` gives `{}`.
- Include ids and inputs that help reproduce. **Never** passwords, password hashes, access or refresh tokens, `JWT_SECRET`, or full auth request bodies.

Return the UUID in 500 responses (`"details": { "errorId": "<uuid>" }`) so a user report can be matched to the log line.

## Warnings are not errors

Some rules warn instead of blocking (design doc D10, side filter): return them alongside a successful result.

```json
{ "budget": { … }, "warnings": [{ "code": "PAID_EXCEEDS_ACTUAL", "entryId": "…" }] }
```

## Fail fast on configuration

Required env vars (`MONGO_URL`, `JWT_SECRET`) are read once at startup and the process exits if any is missing. No fallbacks to hardcoded values.
