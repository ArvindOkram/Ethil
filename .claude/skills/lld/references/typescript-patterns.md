# TypeScript Patterns — Ethil

`tsconfig` has `strict: true`. Keep it that way; `npx tsc --noEmit` must pass.

## Domain values: string enums or literal unions

```typescript
// commons/enums/budget.enum.ts
export enum CalcMethod {
  PER_GUEST = "per_guest",
  PER_UNIT = "per_unit",
  FIXED = "fixed",
  PER_DAY = "per_day",
  PER_VEHICLE_TRIP = "per_vehicle_trip",
  CUSTOM = "custom",
}

export type Side = "bride" | "groom";
export type PlanningFor = Side | "both";
```

- Values match the design doc and are what's stored in MongoDB — never numeric enums.
- Reuse the same enum in the Mongoose schema (`enum: Object.values(CalcMethod)`) and in Joi (`Joi.string().valid(...Object.values(CalcMethod))`), so there is one source of truth.

## Money

```typescript
/** Integer amount in paise (₹1 = 100). */
export type Paise = number;
```

- All amount fields are `Paise`. Joi: `Joi.number().integer().min(0)`. Mongoose: `{ type: Number, min: 0, validate: Number.isInteger }`.
- Multiply quantities and rates, then `Math.round` once at the end of a line total — never store fractions of a paisa.
- Formatting to rupees is the frontend's job.

## Three shapes per entity

Keep them separate — they change for different reasons:

| Shape | Lives in | Example |
|---|---|---|
| Request | `models/request/<domain>.request.ts` | `CreateBudgetRequest` — what the client may send |
| Document | `commons/interface/<domain>.interface.ts` | `Budget` — what's stored |
| Response | `models/response/<domain>.response.ts` | `BudgetResponse` — what the client gets back |

A request type never includes server-owned fields (`ownerId`, `totals`, `estimatedTotal`, `version`, `share.token`). A response type never includes secrets (`passwordHash`) or internal fields.

```typescript
export interface CreateBudgetRequest {
  clientDraftId: string;
  title: string;
  side: PlanningFor;
  totalBudget: Paise;
  // …
}

export type BudgetSummaryResponse = Pick<BudgetResponse, "id" | "title" | "date" | "totals" | "updatedAt">;
```

## Mongoose typing

Infer document types from the schema instead of writing them twice where possible:

```typescript
const budgetSchema = new Schema({ /* … */ }, { timestamps: true });
export type BudgetDocument = InferSchemaType<typeof budgetSchema> & { _id: Types.ObjectId };
export const BudgetModel = model("Budget", budgetSchema);
```

`.lean()` results are plain objects: compare ids with `String(a) === String(b)` or `a.equals(b)`, never `a === b`.

## Request user

```typescript
export interface AuthRequest extends Request {
  userId: string; // set by authenticate
}
```

Prefer a typed `userId` over the current untyped `userData?: any`.

## Avoiding `any`

- `catch (err)` is `unknown`: narrow with `err instanceof Error` before reading `.message`.
- Untrusted input is `unknown` until Joi has validated it.
- If `any` is truly needed (a library gap), confine it to one line with a comment and cast to a real type immediately.

## Function signatures

- Exported functions declare their return type (`Promise<BudgetResponse>`).
- Prefer an options object once a function has more than three parameters or two of the same type next to each other (`(budgetId, ownerId)` is easy to swap — name them in an object if it grows).

## Discriminated unions for variants

```typescript
type PriceSource =
  | { type: "none" }
  | { type: "manual" }
  | { type: "suggested"; priceRefId: string; snapshot: PriceSnapshot };
```

`switch (source.type)` then narrows safely, and adding a variant is a compile error everywhere it isn't handled (with a `never` default).
