# Naming Conventions — Ethil

## Files: `<domain>.<layer>.ts`, kebab-case domain, singular layer

| Layer | Folder | Pattern | Example |
|---|---|---|---|
| Router | `routers/` | `<domain>.route.ts` | `budget.route.ts` |
| Middleware | `middlewares/` | `<name>.middleware.ts` | `validate.middleware.ts` |
| Controller | `controllers/` | `<domain>.controller.ts` | `budget.controller.ts` |
| Service | `services/` | `<domain>.service.ts` | `price-suggestion.service.ts` |
| Repository | `repositories/` | `<domain>.repository.ts` | `catalogue-item.repository.ts` |
| Schema | `schema/` | `<domain>.schema.ts` | `refresh-token.schema.ts` |
| Joi schemas | `validators/` | `<domain>.validator.ts` | `budget.validator.ts` |
| Utility | `utilities/` | `<name>.util.ts` | `budget-calculator.util.ts` |
| Enum | `commons/enums/` | `<domain>.enum.ts` | `budget.enum.ts` |
| Document types | `commons/interface/` | `<domain>.interface.ts` | `budget.interface.ts` |
| Request / response | `models/request`, `models/response` | `<domain>.request.ts` / `.response.ts` | `budget.request.ts` |
| Seed | `seeds/` | `<nn>-<domain>.seed.ts` | `01-locations.seed.ts` |
| Test | `tests/unit/<mirrors src>` | `<source-file>.spec.ts` | `budget.service.spec.ts` |

Known exception: `repositories/vendor.respository.ts` (typo) — imports depend on it; it is removed with the vendor code in M0.

## Functions: verb + noun, camelCase

| Verb | Meaning | Example |
|---|---|---|
| `get…` | service read | `getBudget`, `getSuggestions` |
| `find…` | repository read | `findOwnedById`, `findByClientDraftId` |
| `create…` / `insert…` | new record | `createFromDraft`, `create` |
| `update…` | change | `updateBudget`, `updateIfVersion` |
| `archive…` / `revoke…` / `delete…` | remove or deactivate | `archiveBudget`, `revokeShare` |
| `calculate…` / `recalculate` | pure arithmetic | `calculateLineTotal` |
| `build…` / `to…` | construct or map objects | `buildBudget`, `toBudgetResponse` |
| `is…` / `has…` / `can…` | boolean | `isEntryActive`, `hasTrackedAmounts` |

Controllers use the same name as the service function they call. Repositories don't repeat the domain (`budgetRepository.findOwnedById`, not `findBudgetById`).

## Types

- PascalCase, no `I` prefix in new code: `Budget`, `CatalogueItem`, `CreateBudgetRequest`, `BudgetResponse`.
- Suffix by role: `…Request`, `…Response`, `…Document` (Mongoose).
- Existing `IUser`, `createCategoryDTO` keep their names until that code is touched.

## Enums and constants

- Enum names PascalCase, members `UPPER_SNAKE`, values match the stored strings: `CalcMethod.PER_GUEST = "per_guest"`.
- Constants `UPPER_SNAKE`: `ACCESS_TOKEN_TTL`, `MAX_ENTRIES_PER_BUDGET`.

## Data fields

- MongoDB fields are **camelCase** and match the design doc exactly: `ownerId`, `clientDraftId`, `totalBudget`, `useSectionGuests`, `estimatedTotal`.
- Collections are plural snake_case: `catalogue_items`, `price_references`, `refresh_tokens` (set via the model's collection option when Mongoose's default would differ).
- Amount fields need no unit suffix — all amounts are paise by rule (D8).
- Booleans read as yes/no: `included`, `isActive`, `isCustom`, `useSectionGuests`.
- The existing `phone_number` on users becomes `phone` when auth is reworked (M2).

## Domain words

Use the design doc's terms consistently in code, API and UI copy:

| Use | Not |
|---|---|
| budget | estimate, plan (in code) |
| section | ceremony, stage, group |
| entry | item (an entry is a line in a budget) |
| catalogue item | product, item master |
| category | type, group |
| side (`bride` / `groom` / `both`) | party, family |
| price reference | price, quote |
| template (system / personal) | preset |

Cultural terms keep their original spelling in `originalTerm`; code identifiers stay English (`kujapotSet` is fine as seed data key, not as a field name).

## Log tags

`Error at [<fileName> :: <functionName>]` — the file name without extension, e.g. `[budget.service :: updateBudget]`. See error-handling.md.
