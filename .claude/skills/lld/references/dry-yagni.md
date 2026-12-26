# DRY & YAGNI — Ethil

## DRY: one source of truth per rule

Extract when the **same knowledge** appears a third time — not when code merely looks similar.

| Extract to one place | Where |
|---|---|
| Calculation rules (line totals, active entries, totals) | `utilities/budget-calculator.util.ts` |
| Enum values (calc methods, sides, statuses) | `commons/enums/` — reused by schema, Joi and services |
| Error → response mapping | error middleware |
| Joi validation runner | `middlewares/validate.middleware.ts` |
| Error log line | a small `logError(file, fn, err, details)` helper in `utilities/` |
| ObjectId validation | one helper / Joi rule |

Signs of a DRY problem in this repo:

- The same total computed in two services (it will drift — the shared view and the budget page will disagree).
- Enum strings retyped in Joi and in the schema.
- Five controllers each formatting errors their own way.

### Don't over-DRY

```typescript
// ❌ generic CRUD factory for catalogue, locations and categories
const createCrudController = <T>(service: CrudService<T>) => ({ list, get, create, update, remove });
// Each has different auth, validation and query rules; the factory grows flags for every difference.
```

Three short, obvious functions beat one abstraction with options. Test setup can repeat — readability wins there.

## YAGNI: build for the current milestone

The roadmap (design doc §8) is the boundary. Not in the current milestone → not in the code.

| Tempting | Do instead |
|---|---|
| Add `actualAmount` / `payments` fields "while we're in the budget schema" during M3 | Leave them for T1; MongoDB adds them without a migration |
| Store `anonId` on budgets now | Only `clientDraftId` (D4) |
| Build an Extracto client during M4 | Write price references by hand; Extracto comes later |
| A `PriceSummary` cache collection | Index first; measure against the 10 ms target; cache only if it misses |
| Pagination helpers for 16 districts | Return the list |
| Configurable token lifetimes, feature flags | Constants; add config when something needs it |
| A generic "event" model for future housewarming templates | `eventType: "meitei_wedding"` is enough |

Checklist before adding anything:

1. Which milestone row or design-doc section asks for it?
2. Would anything break today without it?
3. Is it "just in case"?

No row and nothing breaks → leave it out and mention it as a follow-up.

## Constants over magic values

```typescript
// ❌
jwt.sign(payload, secret, { expiresIn: "15m" });
if (entries.length > 500) …

// ✅ in one constants module
export const ACCESS_TOKEN_TTL = "15m";
export const REFRESH_TOKEN_TTL_DAYS = 30;
export const MAX_ENTRIES_PER_BUDGET = 500;
```
