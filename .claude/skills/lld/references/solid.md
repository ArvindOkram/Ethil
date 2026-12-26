# SOLID — applied to Ethil

Ethil uses modules of exported functions, not classes. SOLID still applies; it just shows up as file and function boundaries.

## S — Single responsibility

One reason to change per module.

| Module | Owns | Doesn't own |
|---|---|---|
| `budget.controller.ts` | HTTP in / out | Rules, queries |
| `budget.service.ts` | Budget rules: ownership, idempotency, versioning, applying edits | Arithmetic, Mongoose |
| `budget-calculator.util.ts` | Line totals, active-entry rule, budget totals | Persistence, HTTP |
| `budget.repository.ts` | Budget queries | Deciding what to save |
| `share.service.ts` | Share links, the public summary | Budget editing |

Signals to split: a file passes ~300 lines, has section-header comments, or two unrelated features keep editing it. Example: if `budget.service.ts` grows share-link and template logic, those become `share.service.ts` and `template.service.ts`.

## O — Open / closed

Add behaviour by adding code, not by editing a growing `if` chain.

```typescript
// One function per calculation method; adding a method = adding one entry
const lineTotal: Record<CalcMethod, (entry: Entry, guests: number) => Paise> = {
  [CalcMethod.PER_GUEST]: (e, guests) => guests * (e.rate ?? 0),
  [CalcMethod.PER_UNIT]: (e) => (e.quantity ?? 0) * (e.rate ?? 0),
  [CalcMethod.CUSTOM]: (e) => (e.quantity ?? 0) * (e.rate ?? 0),
  [CalcMethod.PER_DAY]: (e) => (e.quantity ?? 0) * (e.rate ?? 0),
  [CalcMethod.PER_VEHICLE_TRIP]: (e) => (e.quantity ?? 0) * (e.trips ?? 1) * (e.rate ?? 0),
  [CalcMethod.FIXED]: (e) => e.fixedAmount ?? 0,
};
```

`Record<CalcMethod, …>` makes a missing method a compile error.

Don't build a plugin system for two variants — an `if` is fine until the cases grow.

## L — Liskov substitution

A function that accepts a type must work for every value of that type. If `Entry.rate` is optional, code must handle `undefined` (show "Add your price", total 0) rather than assume it's set.

```typescript
// ❌ crashes or produces NaN when rate is missing
const total = entry.quantity * entry.rate;

// ✅ honours the optional contract
const total = (entry.quantity ?? 0) * (entry.rate ?? 0);
```

## I — Interface segregation

Export what callers need, and keep request / document / response types separate (see typescript-patterns.md). The public shared view gets its own narrow `SharedBudgetResponse` — not `BudgetResponse` with fields deleted — so a new private field can't leak by default.

## D — Dependency inversion

Services depend on repository functions, never on models:

```typescript
// ❌ service coupled to Mongoose
import { BudgetModel } from "../schema/budget.schema";
const budget = await BudgetModel.findById(id);

// ✅ service depends on the repository's functions
import budgetRepository from "../repositories/budget.repository";
const budget = await budgetRepository.findOwnedById(id, ownerId);
```

This is also what makes services unit-testable: `jest.mock` the repository and nothing touches MongoDB.
