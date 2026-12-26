---
name: test
description: Write or update Jest unit tests for an Ethil source file, optionally limited to a line range ("src/services/budget.service.ts:40-90"). Creates or extends the matching spec under tests/unit/, mocks the layer below, runs it, and fixes failures.
allowed-tools: Read, Glob, Grep, Edit, Write, Bash
argument-hint: "<src-file>[:<start>-<end>]"
---

Write or update unit tests for: **$ARGUMENTS**

## Step 0 — Check Jest is set up

Read `package.json`. If the `test` script is still the placeholder (`exit 1`) or `jest` is not in devDependencies, stop and say:

> Jest isn't set up yet — it's part of milestone M0. Run `/dev-ticket M0` first, or ask me to set up Jest on its own.

Do not install anything without asking.

## Step 1 — Parse the target

From `$ARGUMENTS` take the file path and the optional line range. No range → cover every exported function in the file.

## Step 2 — Read the code

Read the target lines plus enough of the file to understand them: imports, types, enums, the callers' expectations. List:

- each function and every branch in it (early returns, `if`/`else`, `switch`, thrown errors)
- the dependencies it calls (the layer below — see Step 4)
- what it returns and what it throws

## Step 3 — Find or create the spec

Specs mirror `src/` under `tests/unit/`:

| Source | Spec |
|---|---|
| `src/services/budget.service.ts` | `tests/unit/services/budget.service.spec.ts` |
| `src/utilities/budget-calculator.util.ts` | `tests/unit/utilities/budget-calculator.util.spec.ts` |
| `src/controllers/auth.controller.ts` | `tests/unit/controllers/auth.controller.spec.ts` |

If the spec exists, read it and add to the right `describe` block — do not rewrite unrelated tests. If not, create it.

## Step 4 — Mock the layer below, nothing else

| Testing | Mock | Don't mock |
|---|---|---|
| Pure utility (calculator, formatters) | nothing | — |
| Service | its repositories and utilities with side effects (token signing, hashing) | the calculator and other pure helpers |
| Controller | its service | — use a minimal `req` / `res` stub |
| Middleware | `jsonwebtoken` or the service it calls | — |
| Repository | not unit-tested — repositories are thin Mongoose calls; cover them through integration tests if/when `mongodb-memory-server` is set up |

```typescript
jest.mock("../../../src/repositories/budget.repository");
import budgetRepository from "../../../src/repositories/budget.repository";
import budgetService from "../../../src/services/budget.service";

const mockBudgetRepository = budgetRepository as jest.Mocked<typeof budgetRepository>;
```

For modules with named exports, `jest.mock(path)` then `jest.mocked(namedFn)`.

Silence the error logs the code writes on failure paths, and assert on them where the log is the behaviour being tested:

```typescript
const consoleErrorSpy = jest.spyOn(console, "error").mockImplementation(() => {});
```

Controller `res` stub:

```typescript
const buildRes = () => {
  const res: Partial<Response> = {};
  res.status = jest.fn().mockReturnValue(res);
  res.send = jest.fn().mockReturnValue(res);
  res.json = jest.fn().mockReturnValue(res);
  return res as Response;
};
```

Environment variables (e.g. `JWT_SECRET`): set in `beforeEach`, restore in `afterEach`.

## Step 5 — What to cover

For each function:

1. **Happy path** — realistic Ethil data (a Meitei wedding budget, amounts in paise).
2. **Every branch** — each early return and error path.
3. **Edge values** — empty arrays, missing optional fields, zero, a skipped section, `side` = `bride` / `groom` / `both`.
4. **Errors** — make a mocked dependency reject; assert the error propagates (services) or maps to the right status (controllers).
5. **Calls** — `toHaveBeenCalledWith` on the mocks for anything the function must pass on (especially `ownerId` in every budget query).

Domain cases worth a test wherever the code touches them:

- money stays integer paise; no floating-point totals
- entries in excluded sections, or hidden by the side filter, are not in totals
- `per_guest` entries follow section → budget guest count
- a budget lookup always includes the owner id
- passwords and tokens never appear in returned objects or logs

Structure:

```typescript
describe("budgetService", () => {
  beforeEach(() => jest.clearAllMocks());

  describe("createFromDraft", () => {
    it("should return the existing budget when clientDraftId was already saved", async () => {
      // Arrange
      // Act
      // Assert
    });
  });
});
```

No real network, no real MongoDB, no reliance on `.env` files.

## Step 6 — Run and fix

```bash
npx jest tests/unit/<path>.spec.ts
```

If a test fails, read the output and fix the test setup or assertion. If the code under test is wrong, do not bend the test to pass — report the bug with `file:line` and leave that test failing, clearly named. Repeat until the rest pass.

Report: tests added / updated, pass / fail counts, and any bugs found.
