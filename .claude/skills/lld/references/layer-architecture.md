# Layer Architecture — Ethil

```
HTTP request
  │
  ├─ router        src/routers/<domain>.route.ts         path + middleware chain, nothing else
  ├─ middleware    src/middlewares/*.middleware.ts       authenticate, validate(schema), rate limit
  ├─ controller    src/controllers/<domain>.controller.ts  req → service call → res
  ├─ service       src/services/<domain>.service.ts      business rules, orchestration
  ├─ repository    src/repositories/<domain>.repository.ts  Mongoose queries, .lean()
  └─ schema        src/schema/<domain>.schema.ts         Mongoose models, indexes

  utilities/   pure helpers and wrappers (calculator, hashing, tokens) — no DB
  commons/     shared enums, interfaces, AppError
  models/      request / response shapes per feature
  validators/  Joi schemas per feature
```

## Import direction

```
router → middleware, controller, validators
controller → service, commons, models
service → repository, utilities, commons, models
repository → schema, commons
utilities → commons only
```

Forbidden: controller → repository / schema · service → express / schema · repository → service · utility → service / repository.

## Router

```typescript
const budgetRouter = Router();

budgetRouter.post("/", authenticate, validate(createBudgetSchema), budgetController.createBudget);
budgetRouter.get("/:id", authenticate, validate(budgetIdParamsSchema, "params"), budgetController.getBudget);

export default budgetRouter;
```

Mount it in `src/index.ts`. Public routes simply omit `authenticate`.

## Middleware

- `authenticate` verifies the access token and sets `req.userId`. Nothing else.
- `validate(schema, source = "body")` runs Joi with `stripUnknown: true`, replaces `req[source]` with the validated value, and rejects with 400 on error.

## Controller

Extract input, call **one** service function, send the result. No business conditions, no queries.

```typescript
const createBudget = async (req: AuthRequest, res: Response, next: NextFunction) => {
  try {
    const budget = await budgetService.createFromDraft(req.userId, req.body);
    res.status(HttpStatusCode.CREATED).json(budget);
  } catch (err) {
    next(err); // error middleware maps AppError → status; anything else → 500
  }
};
```

## Service

All business rules live here: ownership, idempotency, recalculation, side filter, warnings.

```typescript
const createFromDraft = async (ownerId: string, draft: CreateBudgetRequest): Promise<BudgetResponse> => {
  const existing = await budgetRepository.findByClientDraftId(ownerId, draft.clientDraftId);
  if (existing) return toBudgetResponse(existing);       // idempotent retry

  const budget = buildBudget(ownerId, draft);            // map request → document shape
  const calculated = budgetCalculator.recalculate(budget); // pure
  const saved = await budgetRepository.create(calculated);
  return toBudgetResponse(saved);
};
```

Services throw `AppError` for expected failures (not found, conflict, invalid state). They don't know about `req`, `res` or status codes beyond what `AppError` carries.

## Repository

Data access only. Validate ObjectIds, scope by owner, return plain objects.

```typescript
const findOwnedById = async (budgetId: string, ownerId: string) => {
  if (!Types.ObjectId.isValid(budgetId)) return null;
  return BudgetModel.findOne({ _id: budgetId, ownerId }).lean();
};

const updateIfVersion = async (budgetId: string, ownerId: string, version: number, update: BudgetUpdate) =>
  BudgetModel.findOneAndUpdate(
    { _id: budgetId, ownerId, version },
    { $set: update, $inc: { version: 1 } },
    { new: true },
  ).lean();
```

No business rules: a repository doesn't decide that archived budgets are hidden — the service passes `status: "active"`.

## Schema

Mongoose model + indexes, `timestamps: true`. Validation that protects data integrity (required, `min: 0`, enums) belongs here too; request validation belongs to Joi.

```typescript
budgetSchema.index({ ownerId: 1, clientDraftId: 1 }, { unique: true });
budgetSchema.index({ "share.token": 1 }, { unique: true, sparse: true });
```

## Pure modules

The budget calculator (`utilities/budget-calculator.util.ts`) takes a budget object and returns a new one with `estimatedTotal`s and `totals` filled in. No imports from repositories, no `Date.now()`, no randomness. The React app mirrors it, so keep it small and dependency-free.

## Request flow example — `PATCH /budgets/:id`

```
router      authenticate → validate(params) → validate(body) → controller
controller  budgetService.updateBudget(req.userId, req.params.id, req.body)
service     load owned budget (404 if none) → apply changes → recalculate → updateIfVersion
            → null? 409 Conflict (someone else saved first)
repository  findOneAndUpdate({ _id, ownerId, version }, …)
controller  200 + updated budget
```
