---
name: pre-flight-check
description: >-
  Pre-commit and pre-deploy checklist for backend and full-stack changes:
  typecheck/lint gates, API response envelope consistency, router ordering
  (static vs. dynamic routes), schema/column verification before writes,
  checking mutation return values instead of assuming success, and keeping
  frontend form fields aligned with backend validation schemas. Use when the
  user says "deploy", "commit", "ship", "push", or "ready to merge" for a
  backend or full-stack change, before committing any change that touches route
  handlers, service/repository layers, or shared validation logic, or when
  reviewing a PR for common full-stack bug patterns before it merges.
license: MIT
metadata:
  author: jadmadi
  version: "1.1.0"
---

# Pre-Flight Check

A checklist to run before committing or deploying backend and full-stack
changes. The bugs it catches aren't things a typechecker or linter will find
— they're mismatches between two places that are supposed to agree (route
order, schema vs. query, frontend field vs. backend schema, response
envelope shape), or a call site that never checked whether the thing it
called actually succeeded.

This skill is a template. Steps 3, 5, 8, 10, and 11 reference conventions
(response envelope shape, schema location, table ownership, batch semantics,
database engine) that differ per project — adapt the specifics to whatever
this repo actually does. The value is in the *shape* of each check, not the
literal example.

## When to invoke

- Before committing any change that touches route handlers, service/repository layers, shared validation schemas, ORM queries, or migrations
- Before deploying a backend or full-stack change to production
- When the user says "deploy", "commit", "ship", "push", or "ready to merge" for a backend or full-stack change
- When reviewing a PR that touches backend or full-stack logic

Do not run the full checklist for docs-only, copy, static-asset, or lockfile-only
changes with no backend surface, or for trivial renames with no behavior change.

## Execution

1. Read the diff or staged files first and identify the affected handlers, services, queries, schemas, and forms.
2. Apply each check below to the changed code. Mark each item pass, fail, or not applicable with one line of evidence.
3. Do not claim a command ran if it did not. Fix issues in scope; leave unrelated legacy warnings or refactors alone.

## Steps

1. **Typecheck:** Run the project's configured typecheck command (`tsc --noEmit`, a package script, or language equivalent) on the changed code — must exit 0. Do not add a new toolchain just for this check.
2. **Lint:** Run the project's configured linter. Fail on errors and new warnings; do not churn unrelated legacy warnings unless the repo policy explicitly requires fixing them.
3. **API response shape:** Confirm every route handler returns the same response envelope the rest of the API uses (consistently `{ success: true, data: {...} }`, or consistently flat fields — whichever this project has standardized on), including error paths for validation, auth, and not-found failures. A handler that breaks the pattern silently breaks every client that destructures the standard shape.
4. **Route order:** In routers that match in registration order (Express-style), static/specific routes (`/export`, `/stats`, `/me`) must be registered before parameterized routes (`/:id`) that would otherwise shadow them. Confirm the framework's actual precedence rules rather than assuming every router behaves this way.
5. **Schema vs. query:** Verify every column referenced in an `INSERT`/`UPDATE`/`SELECT` exists on the target table with the expected type/nullability/default where relevant. Check the migration/schema file or introspect the database — don't assume from the variable name.
6. **Result checking:** Every call to a create/update/delete function must check its return value or catch thrown errors before treating the operation as successful — not just `await repo.create(...)` and moving on. `if (!result.success) return { success: false, error: result.error }` is one convention; match the project's actual error contract.
7. **Field names:** Frontend form field names must match the backend validation schema's field names exactly, or be mapped explicitly in one shared place. A silent mismatch (`name` vs. `full_name`) fails validation without an obvious error.
8. **Column ownership:** Before writing `UPDATE <table> SET <column> = ?`, confirm the column actually lives on that table — not a related or parent table that happens to get joined in elsewhere.
9. **Counts:** Never derive a total count from `array.length` of a paginated list response — that's capped at page size. Use a dedicated count/stats endpoint or `COUNT` query with the same filters, authorization, and tenant scope as the list query.
10. **Batch semantics:** If the database's batch/transaction API is all-or-nothing (e.g. Cloudflare D1's `db.batch([...])`), one failing statement rolls back the entire batch. Keep one batch only when all statements must commit together; if partial success should be preserved, split into small independent batches or per-item operations.
11. **ORM writes on SQLite-family databases:** If an ORM create/update silently returns no row, inspect the generated SQL and ORM version before assuming `RETURNING` is unsupported. Current SQLite and Cloudflare D1 support `RETURNING`, including `INSERT ... ON CONFLICT ... RETURNING` and `UPDATE ... WHERE ... RETURNING` for atomic writes (see `cf-d1-audit` for D1 specifics). Prefer an atomic `RETURNING` statement or a `batch([...])` write+read over a separate write-then-read, which adds a round trip and a race; check how the ORM exposes returned rows.
12. **Post-deploy verification:** When deployment is part of the task, hit the affected endpoint(s) with safe test data (on staging, or with a record you clean up if testing production), and confirm the response, logs/status, and resulting database state match expectations — don't rely solely on a 200 response.

## Common bug patterns to check for

| Pattern | Bug | Fix |
|---------|-----|-----|
| ORM `.returning()` / `RETURNING` on a SQLite-family DB returns no rows | Older ORM/engine version or wrapper may not support or forward returned rows; current SQLite and D1 support `RETURNING` | Inspect generated SQL and ORM version; use atomic `INSERT/UPDATE ... RETURNING` or a batch write+read instead of assuming unsupported |
| `INSERT INTO x (... column_not_in_schema)` | Column doesn't exist | Check the schema first; migrate if the column is genuinely needed |
| `await repo.create(db, data)` with no result check | Failure is silently reported as success | Check the return value or thrown error according to the repo contract; `if (!result.success) return { success: false, error: result.error }` |
| `router.get('/:id')` defined before `router.get('/export')` | The static route is never reached — `/export` is parsed as `id="export"` | Register static/specific routes before parameterized ones in registration-order routers |
| Inconsistent response envelope (`{ created: 5 }` vs. `{ success, data }`) | Client expects `response.data` and gets `undefined` | Standardize on one envelope shape across success and error responses |
| Frontend field `name` vs. backend schema field `full_name` | Validation silently drops or rejects the field | Align field names between the form and the validation schema, or map them explicitly in one place |
| `UPDATE <domain_table> SET status = ?` when `status` actually lives on a shared/parent table | Query succeeds but updates nothing, or updates the wrong row | Verify column location in the schema before writing the query |
| `paginatedList.length` used as "total" | Always returns the page size, not the true total | Use a dedicated count/stats endpoint with the same filters and tenant scope |
| Single `db.batch([...])` for independent bulk writes | One failed statement rolls back every item in the batch | Chunk into independent batches or run items separately when partial success should be preserved |

## Related Skills

- **`cf-d1-audit`**: If this project uses Cloudflare D1, run it for a deeper
  pass on query patterns (N+1, missing indexes, batching, `RETURNING` usage)
  beyond what this checklist covers.
- **`cf-cpu-audit`**: If this project runs on Cloudflare Workers, run it
  alongside a deploy check to catch CPU-time regressions before they ship.
