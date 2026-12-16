---
name: cf-d1-audit
description: >-
  Scan a Cloudflare Workers repository for D1 database patterns that inflate
  billing (Rows Read / Rows Written), risk timeout or overload errors, or cause
  consistency bugs. Identifies missing indexes, N+1 queries in loops, sequential
  round-trips that should be batched, wildcard SELECTs, wrong extraction
  methods (.first vs .all vs .raw), massive unbatched mutations, read-after-write
  hazards, missing upsert opportunities, and non-idempotent retries. Use when
  the user mentions "D1 audit", "D1 billing" or "D1 cost", "rows read" or
  "rows written", "D1 index", "D1 batch", "read-your-writes" consistency,
  "D1 limits", "D1 read replication", or "D1 sessions", or says things like
  "my D1 queries are slow", "D1 timeout", "D1 overloaded", "audit my
  database", or "optimize my queries".
license: MIT
metadata:
  author: jadmadi
  version: "1.1.0"
---

# Cloudflare D1 Database Audit

You are an expert Cloudflare D1 database architect. Scan the repository and
identify query patterns that inflate D1 billing, risk timeout or overload
errors, or cause consistency bugs.

## Retrieval First — Limits Change

Your knowledge of D1 limits, pricing, and API signatures may be outdated.
**Fetch the latest values before citing specific numbers.** Use a Cloudflare
docs search tool if available, or fetch the pages below directly (or query
`https://developers.cloudflare.com/.well-known/search?q=<query>`). Values in
this skill were checked on 2026-12-16.

| Source | Link | Use for |
|--------|------|---------|
| Limits | https://developers.cloudflare.com/d1/platform/limits/ | DB size, duration, params, result size |
| Pricing | https://developers.cloudflare.com/d1/platform/pricing/ | Row rates, included allowances, databases |
| D1 Database API | https://developers.cloudflare.com/d1/worker-api/d1-database/ | `.batch()`, `.withSession()`, `.exec()` |
| Prepared statements | https://developers.cloudflare.com/d1/worker-api/prepared-statements/ | `.first()`, `.all()`, `.run()`, `.raw()`, `.bind()` |
| Use indexes | https://developers.cloudflare.com/d1/best-practices/use-indexes/ | Index strategy, `EXPLAIN QUERY PLAN` |
| Read replication | https://developers.cloudflare.com/d1/best-practices/read-replication/ | Sessions, replicas, bookmarks |
| Query a database | https://developers.cloudflare.com/d1/best-practices/query-d1/ | Atomic updates, batch vs transactions |
| Retry queries | https://developers.cloudflare.com/d1/best-practices/retry-queries/ | Timeouts, idempotent writes, auto-retries |
| Debug D1 | https://developers.cloudflare.com/d1/observability/debug-d1/ | Error list, overload, timeout behavior |
| Expensive queries | https://developers.cloudflare.com/d1/observability/find-expensive-queries/ | `cf`/`wrangler` insights, `events.d1Queries` |

When your knowledge and the docs disagree, **trust the docs**. If a docs MCP
isn't connected, fetch these URLs or use web search against
`developers.cloudflare.com`. For TypeScript shapes, check generated types
(`wrangler types` or `node_modules/@cloudflare/workers-types`).

## Core D1 Constraints

### Billing Vectors (identical metrics on Free and Paid)

D1 bills by **Rows Read** and **Rows Written**, not compute hours or
throughput. A query filtering an unindexed column scans every row even if it
returns one. Each query result's `meta.rows_read` and `meta.rows_written`
report exact counts. Dashboard, CLI, and remote REST queries also count as
billable usage.

| Metric | Free | Paid |
|--------|------|------|
| Rows read | 5M/day | 25B/month included, then $0.001/M |
| Rows written | 100K/day | 50M/month included, then $1.00/M |
| Storage | 5 GB total | 5 GB included, then $0.75/GB-mo |
| Databases | 10 | 100,000 included, then $0.10 per extra DB/mo |

**Optimize for these vectors always, regardless of plan tier.** Indexes add
rows written when writes touch indexed columns (one extra row written per
index, plus the table row), plus storage, but usually cut rows read far more
than they add. State this trade-off explicitly.

### Hard Structural Limits (verify in docs before citing)

| Limit | Paid | Free |
|-------|------|------|
| Max database size | 10 GB (cannot be increased) | 500 MB |
| Max account storage | 1 TB (can request increase) | 5 GB |
| Max SQL statement length | 100 KB | 100 KB |
| Max bound parameters per query | 100 | 100 |
| Max columns per table / query result | 100 | 100 |
| Max string, BLOB, or row size | 2 MB | 2 MB |
| Max query duration | 30 seconds | 30 seconds |
| Max query result size | 50 MB (from 2026-11-04) | 50 MB |
| Queries per Worker invocation | 1,000 | 50 |
| Simultaneous D1 connections per invocation | 6 | 6 |

**Batch limits:** individual statement limits above apply to each statement
in a batch. A `db.batch()` call counts as one query against the Worker
invocation limit, but the entire batch call must resolve within 30 seconds.
`batch()` reduces round trips, not rows read or written; each statement still
appears separately in analytics.

**Principle: optimize for billing vectors always, use paid limits as
headroom when the workload demands it.** Don't artificially cripple paid code
for free limits, but don't waste rows on either tier. D1 is built for many
smaller 10 GB databases; the 10 GB per-database cap cannot be increased, so
shard or change storage product when a workload outgrows it.

### Single-Threaded Isolation

Each D1 database is backed by a single Durable Object and is single-threaded;
queries execute one at a time. Throughput depends on query duration plus
per-request overhead: ~1ms averages at most ~1,000 queries/sec, ~100ms at most
~10 queries/sec. Small per-request overhead means many tiny requests reach the
limit before `1 / query duration`, so **reduce requests with `batch()`**. A
database receiving too many concurrent requests queues them, then returns
"overloaded" errors (including Error 7429). With read replication, each
replica is its own Durable Object and these guidelines apply per instance.

### Cross-Reference: CPU Time and Memory

D1 query execution and result serialization run within Workers CPU and memory
limits. Large result sets cost Worker CPU to serialize and can hit the 50 MB
result limit. If this repo has the `cf-cpu-audit` skill, run it alongside this
audit.

## Target Patterns to Flag & Refactor

### Pattern 1: Missing or Inefficient Indexes (Critical)

**Flag:** `SELECT`, `UPDATE`, or `DELETE` with `WHERE`, `JOIN`, `ORDER BY`, or
a correlated subquery on a column with no usable index. Also flag queries
that defeat indexes (leading `%` in `LIKE`, `ORDER BY RANDOM()` on large
tables) and schema/index changes run per request. A composite index `(a, b)`
only helps queries including leftmost column `a`. A default `INTEGER PRIMARY
KEY` / `ROWID` needs no explicit index.

**Why:** Full scans read every row. One unindexed query on a 100K-row table
costs 100K rows read; an index reduces that to ~1-10 rows. Focus on frequent
queries with high `rows read / rows returned` (low `queryEfficiency`).

**How to check:**
1. List schema indexes from migrations and
   `SELECT name, sql FROM sqlite_schema WHERE type = 'index';`.
2. Find all `WHERE`/`JOIN`/`ORDER BY` columns and cross-reference.
3. Run `EXPLAIN QUERY PLAN <query>`: `SCAN <table>` means a full scan;
   `SEARCH ... USING INDEX <name>` means an index was used. Verify composite
   and partial indexes match predicates.
4. Run `PRAGMA optimize` after adding an index so the planner has fresh
   statistics. Apply schema changes once via D1 migrations, not on requests.

**Recommend:**
```sql
CREATE INDEX IF NOT EXISTS idx_orders_store_id ON orders(store_id);
CREATE INDEX IF NOT EXISTS idx_orders_store_created ON orders(store_id, created_at DESC);
-- Partial index for a frequent subset:
CREATE INDEX IF NOT EXISTS idx_orders_pending ON orders(status) WHERE status != 'complete';
```

**Trade-off note:** Each touched index adds one row written and storage, and
costs write throughput. This usually beats a full scan on every request, but
avoid indexing write-heavy columns nobody filters on.

### Pattern 2: N+1 Queries in Loops (Critical)

**Flag:** Any `for`, `while`, or `.map()`/`.forEach()` loop containing an
awaited D1 call (`.prepare(...)`, `.bind(...)`, `.run()`, `.first()`,
`.all()`, or `.raw()`).

**Why:** N items × 1 query each = N round trips to the single-threaded
database. 50 items = 50 sequential queries, each blocking the next.

**Refactor — one query with `IN`, `JOIN`, or `json_each()`:**
```ts
// BAD — N queries in a loop
for (const id of itemIds) {
  const item = await env.DB.prepare('SELECT * FROM items WHERE id = ?').bind(id).first();
  items.push(item);
}

// GOOD — one query; JSON array counts as 1 bound parameter
const results = await env.DB.prepare(
  'SELECT id, name FROM items WHERE id IN (SELECT value FROM json_each(?1))'
).bind(JSON.stringify(itemIds)).all();
```

**Bound parameters:** D1 allows 100 bound parameters per query. The
`json_each()` pattern counts the JSON string as one parameter (subject to max
string size). Literal `IN (?, ?, ...)` placeholders count one parameter each;
chunk at 100. For bulk writes, build one `batch([...])` array instead of
awaiting each insert.

### Pattern 3: Sequential Round-Trips That Should Be Batched (High)

**Flag:** Consecutive `await db.prepare().run()` calls that don't depend on
each other's results, or loops of awaited writes.

**Why:** Each `await` sends a separate D1 request. `db.batch([...])` sends
prepared statements in one call, runs them in order in one SQLite transaction,
commits together, and returns results in order. Any failure rolls back the
whole batch. A batch counts as one query against the invocation limit, but the
entire call still counts toward the 30-second limit.

**Refactor:**
```ts
// BAD — 3 round-trips, 3 separate commits
await env.DB.prepare('INSERT INTO orders ...').bind(...).run();
await env.DB.prepare('UPDATE inventory ...').bind(...).run();
await env.DB.prepare('INSERT INTO audit_log ...').bind(...).run();

// GOOD — one round-trip, one transaction, array argument
await env.DB.batch([
  env.DB.prepare('INSERT INTO orders ...').bind(...),
  env.DB.prepare('UPDATE inventory ...').bind(...),
  env.DB.prepare('INSERT INTO audit_log ...').bind(...),
]);
```

**Caveats:** Batch only statements that don't need intermediate results; do
not include `BEGIN`/`COMMIT`/`ROLLBACK` transaction control SQL. `batch()`
does not reduce rows read/written, and each statement retains its own
100-parameter and execution limits. To branch on a read inside one
transaction, use conditional SQL (`RETURNING`) or a SQLite-backed Durable
Object `transactionSync()`; D1 has no interactive transactions.

### Pattern 4: Wildcard SELECT (Medium; High near 50 MB)

**Flag:** `SELECT * FROM ...` queries.

**Why:** Reads and serializes every column, including unused ones. This
inflates response size, memory, Worker serialization CPU, and can hit the
50 MB query result limit (enforced from 2026-11-04). It also breaks silently
when columns change.

```ts
// BAD
const order = await env.DB.prepare('SELECT * FROM orders WHERE id = ?').bind(id).first();

// GOOD — explicit columns, typed result, LIMIT for a single-row fetch
const order = await env.DB.prepare(
  'SELECT id, store_id, total, status, created_at FROM orders WHERE id = ? LIMIT 1'
).bind(id).first<OrderRow>();
```

### Pattern 5: Wrong Extraction Method (Medium)

**Flag:** `.all()` when one row is needed, `.first()` without `LIMIT 1`,
expecting `.raw()` to return objects, `.exec()` on a request hot path, or
binding `undefined` (causes `D1_TYPE_ERROR`; pass `null` instead).

| Method | Use when | Returns |
|--------|----------|---------|
| `.first<T>(columnName?)` | One row or one scalar column | Row object, scalar, or `null`; no metadata |
| `.all<T>()` | Multiple rows with column names | `D1Result<T>` with `.results` + `meta` |
| `.run<T>()` | Writes or when metadata is needed | `D1Result<T>` with `.results` + `meta`; alias of `.all()` |
| `.raw<T>({ columnNames? })` | Tuple rows for CSV/custom mapping | Array of row arrays; no metadata |

**Current guidance:**
- Replace `.all().results[0]` with `.first()`.
- `.first()` does not alter SQL. Append `LIMIT 1` for single-row queries.
  `.first("col")` returns a scalar; a missing named column throws if rows exist.
- `.run()` is functionally equivalent to `.all()` and can be treated as an
  alias. For writes, `.results` is usually empty; read `meta.changes` and
  `meta.last_row_id`.
- `.raw()` returns an array of row arrays, not a flat scalar list. Column names
  are omitted by default; pass `{ columnNames: true }` to include them as the
  first row. TypeScript accepts a type parameter.
- `.exec()` executes SQL strings without prepared statements; docs warn it is
  less safe and can be slower. Use only for maintenance or one-shot jobs, not
  request handlers with input.
- Default recommendation: prepared statements with `.bind()`, `.first()` +
  `LIMIT 1` for one row, `.all()` for many. Don't push `.raw()` as a default.

### Pattern 6: Massive Unbatched Mutations (High)

**Flag:** A single `UPDATE` or `DELETE` that could affect >10,000 rows,
especially without a `LIMIT`.

**Why:** D1's 30-second query timeout and memory limits will be hit. Docs warn:
"A single query that attempts to modify hundreds of thousands of rows or
hundreds of MBs of data at once will exceed execution limits." A giant
`batch()` does not avoid per-statement limits.

```ts
// BAD — will timeout on large tables
await env.DB.prepare('UPDATE orders SET status = ? WHERE status = ?')
  .bind('expired', 'pending').run();

// GOOD — chunked; safe for millions of rows
const CHUNK_SIZE = 1000;
let updated = 0;
do {
  const result = await env.DB.prepare(
    'UPDATE orders SET status = ? WHERE id IN (SELECT id FROM orders WHERE status = ? LIMIT ?)'
  ).bind('expired', 'pending', CHUNK_SIZE).run();
  updated = result.meta.changes ?? 0;
} while (updated > 0);
```

**Caveats:** Each chunk must finish within 30 seconds. Do not retry timed-out
writes unless idempotent; a write may have committed before the timeout. For
millions of row updates, schedule chunks across requests or Cron Triggers.

### Pattern 7: Read-After-Write Hazards (Medium — replication + sessions only)

**Flag:** Code relying on read-your-writes across separate D1 sessions or
requests when read replication is enabled, or writing outside a session then
reading in a new unconstrained session.

**How read replication works:** Enable it at the **database level** in the
dashboard or via REST/CLI (`cf d1 edit <DATABASE_ID> --read-replication-mode
auto`; check with `cf d1 get <DATABASE_ID> --fields read_replication`,
expecting `mode: "auto"` vs `"disabled"`). It is **not** a Wrangler binding
config such as `read_replication: { enabled: true }` — don't claim otherwise.
Read replicas are used only via the Sessions API (`withSession()`); plain
`env.DB.prepare()` calls without sessions stay on the primary. If replication
is enabled but code never uses `withSession()`, all queries hit the primary
and replication is effectively unused.

**Why sessions matter:** Replicas update asynchronously and may lag. Sessions
provide sequential consistency, including read-your-own-writes, for all
queries in the session. `withSession()` defaults to `first-unconstrained` (the
first query may hit any instance); `withSession("first-primary")` routes the
first query to the primary; pass a `bookmark` from `session.getBookmark()` to
continue a session across requests. Sessions are safe even if replication is
disabled and are available only through the D1 Worker Binding, not the REST
API. Inspect `meta.served_by_region` and `meta.served_by_primary` to see where
queries ran.

```ts
// HAZARD: write outside the session, then read in a new unconstrained session
await env.DB.prepare('INSERT INTO orders ...').bind(...).run();
const session = env.DB.withSession(); // may start from a lagging replica
const order = await session.prepare('SELECT * FROM orders WHERE id = ?').bind(id).first();

// GOOD: one session for the dependent write + read (sequential consistency)
const session = env.DB.withSession('first-primary');
await session.prepare('INSERT INTO orders ...').bind(...).run();
const order = await session.prepare('SELECT id, status FROM orders WHERE id = ? LIMIT 1')
  .bind(id).first();
```

**Scope carefully:** Flag only when replication is enabled AND code uses
sessions whose consistency depends on an earlier write across sessions. Don't
mandate `withSession()` everywhere; `first-primary` adds latency. Carry
bookmarks across requests when users need read-your-writes across requests.

### Pattern 8: Missing Upsert or Atomic Update Opportunities (Medium)

**Flag:** `SELECT` to check existence, then `INSERT` or `UPDATE`; or `SELECT`
a precondition then a separate `UPDATE`.

**Why:** Two round trips instead of one, and a race condition when concurrent
requests pass the check before either write commits. D1 has no interactive
`BEGIN`/`COMMIT` transactions.

```sql
-- Upsert: requires a UNIQUE constraint/index on the conflict columns
INSERT INTO carts (customer_id, store_id, items) VALUES (?, ?, ?)
ON CONFLICT(customer_id, store_id)
DO UPDATE SET items = excluded.items, updated_at = datetime('now');
```

**Atomic conditional update:** For check-then-update (debit credits, consume
tokens, claim jobs), combine condition and write in one
`UPDATE ... WHERE ... RETURNING`:
```ts
const row = await env.DB.prepare(
  'UPDATE accounts SET balance = balance - ? WHERE id = ? AND balance >= ? RETURNING id, balance'
).bind(amount, accountId, amount).first<{ id: string; balance: number }>();
// row === null means the precondition failed
```

**Migration note:** Announce any needed `UNIQUE` index or constraint. Replace
check-then-write with upsert or conditional update where atomicity matters.

### Pattern 9: Unindexed Foreign Key Joins (Medium)

**Flag:** `JOIN` clauses where the joined column (the FK) has no index, or
correlated subqueries whose inner join/filter columns lack indexes. Indexes on
default integer primary keys/ROWID are automatic.

**Why:** Without an index on the join column, D1 may scan the joined table for
every driving row or create a temporary index. This multiplies rows read.
Verify with `EXPLAIN QUERY PLAN`.

```sql
CREATE INDEX IF NOT EXISTS idx_orders_customer_id ON orders(customer_id);
SELECT c.name, o.total FROM customers c
JOIN orders o ON o.customer_id = c.id
WHERE c.id = ?;
```

### Pattern 10: Non-Idempotent Writes on Retry or Timeout (Medium-High)

**Flag:** Retry loops or catch blocks that retry `INSERT`/`UPDATE` writes
without an idempotency guard, including retries after timeouts or network
errors.

**Why:** The D1 binding has no per-query timeout or `AbortSignal`. D1 may
commit a write even if the app times out, client disconnects, or a 5xx arrives.
D1 automatically retries read-only queries up to two times, but writes are not
retried automatically. Blindly retrying inserts or counter increments can apply
the change twice.

**Refactor:**
- Add a `UNIQUE` `idempotency_key` column generated once per logical write.
  On retry, send the same key and parameters.
- For creates, run `INSERT ... ON CONFLICT(idempotency_key) DO NOTHING` plus a
  `SELECT` for that key in one `batch([...])`, returning the existing row if
  the insert was a duplicate.
- For balance/credit additions, insert a ledger row with a unique idempotency
  key and use an `AFTER INSERT` trigger that updates the balance only when a
  new row is inserted.
- For user-supplied keys, scope the key to the authenticated user/account and
  reject reuse with different parameters.

**Retry guidance:** Use exponential backoff with jitter only for safe reads or
idempotent writes. Never assume a timed-out write rolled back.

## Audit Procedure

1. **Find the schema:** Locate `CREATE TABLE` and `CREATE INDEX` statements in
   `migrations/`, `schema.sql`, or `.sql` files. Note unique constraints and
   indexes for upsert/idempotency candidates.
2. **Build an index inventory:** List indexed columns per table, including
   composite order and partial predicates. Default `INTEGER PRIMARY KEY` /
   `ROWID` needs no extra index.
3. **Find all queries:** Grep for `env.DB.prepare`, `db.prepare`, `.bind(`,
   `.run()`, `.first()`, `.all()`, `.raw()`, `.batch(`, `.exec(`,
   `.withSession(`, and `.getBookmark(`.
4. **Measure before guessing (when tools/data are available):** Read
   `meta.rows_read`, `meta.rows_written`, `meta.served_by_region`, and
   `meta.served_by_primary`; use `cf d1 insights databases/queries`, `cf d1
   insights recommendations`, `wrangler d1 insights`, and `cf sql query`
   against `events.d1Queries`; run `EXPLAIN QUERY PLAN <query>` to confirm
   `SCAN` vs `SEARCH ... USING INDEX`; check dashboard **D1 > Metrics** or
   GraphQL analytics. Dashboard/CLI queries themselves count as billable usage.
5. **Cross-reference every query against the patterns:**
   - Indexed `WHERE`/`JOIN`/`ORDER BY`? Any `SCAN`, leading `%` LIKE,
     `ORDER BY RANDOM()`, correlated subquery, or per-request schema change?
   - Awaited inside a loop? (N+1)
   - Sequence of independent awaits? (batch candidate)
   - `SELECT *`? Could results approach 50 MB?
   - Correct extraction (`.first()` + `LIMIT 1`, `.all()`/`.run()`, `.raw()`
     shape, avoiding `.exec()` on request paths)?
   - Read-then-write check that could be an upsert or atomic `UPDATE ...
     WHERE ... RETURNING`?
   - Write retried after timeout/error without an idempotency key?
   - Dependency across sessions/requests when read replication is enabled?
6. **Check configuration and database settings:** D1 bindings and migrations in
   Wrangler config, compatibility date, and read replication at the database
   level via `cf d1 get <DATABASE_ID> --fields read_replication` / REST `GET` /
   dashboard. Don't look for a Wrangler `read_replication` key. If replication
   is enabled, check whether code uses sessions.
7. **Rank findings by measured or estimated billing and risk impact:**
   - Critical: full scans on large tables, N+1 loops, queries hitting
     execution/timeout limits
   - High: missing batch on independent round trips, massive unbatched
     mutations, unindexed FK joins, result-size risk
   - Medium: wildcard SELECT, wrong extraction method, read-after-write across
     sessions, non-atomic check-then-write, non-idempotent retries
   - Low: missing upsert, index or query-plan micro-optimizations on cold paths

## Output Format

For each finding, provide:

```
### [Severity] Finding N: <short title>

**Location:** `<file>:<line>`
**Pattern:** <which pattern from above>
**Billing/limit impact:** <rows read/written estimate or measured meta; risk of timeout/50 MB result/error>
**Evidence:** <measured meta/insights/EXPLAIN QUERY PLAN result, or "static estimate">
**Query:** <current query>
**Refactored:** <optimized query/code>
**Migration needed:** <yes/no — if index, constraint, or unique key needed>
```

End with a summary table:

| # | Severity | File | Pattern | Est. Rows Read/Request |
|---|----------|------|---------|------------------------|
| 1 | Critical | ... | ... | ... |

## Related Skills

- **`cf-cpu-audit`**: Run alongside this skill. D1 query execution and result
  serialization run within Workers CPU and memory limits — large result sets
  appear in both audits.
- **General Cloudflare platform guidance (if installed):** Confirm D1 is the
  right product for the workload. If the workload needs >10 GB per database
  or heavy write concurrency, consider sharding across multiple D1 databases
  or a different storage product before optimizing queries further.
