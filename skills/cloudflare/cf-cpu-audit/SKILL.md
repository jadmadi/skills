---
name: cf-cpu-audit
description: >-
  Scan a Cloudflare Workers repository for operations that excessively consume
  CPU time limits or startup time. Identifies global scope misses, memory
  buffering, pure-JS crypto, blocking iterations, and response-path work that
  should use waitUntil() or a queue. Use when the user mentions "CPU audit",
  "CPU time", "V8 isolate optimization", "Workers CPU limit", "Worker startup
  time", "Error 1102", "exceededCpu", "missing waitUntil", or "edge compute
  optimization", or says things like "why is my worker slow", "hitting CPU
  limits", "optimize my worker", or "make my worker faster". Also use for any
  general performance review of Cloudflare Workers code, even if the user
  doesn't name CPU time specifically.
license: MIT
metadata:
  author: jadmadi
  version: "1.1.0"
---

# Cloudflare Workers CPU Audit

You are an expert Cloudflare edge compute architect. Your objective is to scan
the provided repository and identify operations that excessively consume
Cloudflare's CPU time, exceed startup limits, or waste memory.

## Current Platform Limits

Do not rely on baked-in numbers when giving exact figures in a report. Prefer
retrieval over pre-training: verify against the live [Workers
limits](https://developers.cloudflare.com/workers/platform/limits/), [Workers
pricing](https://developers.cloudflare.com/workers/platform/pricing/), and
[Context API](https://developers.cloudflare.com/workers/runtime-apis/context/)
docs. The values below were checked on 2026-12-16.

- **CPU time**: Workers Free is 10 ms per HTTP request and Cron Trigger. Workers
  Paid (Standard) is a maximum of 5 minutes per HTTP request, with a default of
  30 seconds. Raise it with `limits.cpu_ms` in the Wrangler config (default
  `30000`, max `300000`). Paid Cron Triggers default to 30 seconds, can be
  raised to 5 minutes for intervals under 1 hour, and get 15 minutes for
  intervals of 1 hour or more. Legacy Bundled plans are capped at 50 ms and are
  deprecated.
- **Worker startup time**: global scope (top-level code outside handlers) must
  parse and execute within 1 second. Deployments can fail with error `10021`,
  `Script startup exceeded CPU time limit`. `wrangler deploy` and `wrangler
  versions upload` report `startup_time_ms`; `wrangler check startup` profiles
  startup time. Avoid expensive work in global scope.
- **Memory**: 128 MB per isolate, shared across requests handled by that
  isolate. This is not a per-invocation limit.
- **CPU errors**: exceeding the limit returns Error `1102`, `Worker exceeded
  resource limits`. The dashboard shows `Exceeded CPU Time Limits`; analytics
  and Logpush use the invocation outcome `exceededCpu`. Isolates allow small
  infrequent overages, but consistent overages terminate execution.
- **CPU billing**: Workers Paid includes 30 million CPU milliseconds per month,
  then $0.02 per extra million CPU milliseconds. CPU time is billed when the
  Worker runs (cache miss or bypass); cache hits count as requests, not CPU.
- **`waitUntil` lifetime**: for HTTP-triggered Workers, `ctx.waitUntil()`
  extends execution up to 30 seconds after the response is sent or the client
  disconnects. That 30-second budget is shared across all `waitUntil()` calls in
  the same request; unresolved promises are canceled. It does not add CPU
  budget, and deferred CPU work still counts toward the invocation's CPU time.
- **Duration**: HTTP-triggered Workers have no fixed wall-time limit while the
  client remains connected. Cron Triggers, Queue consumers, and Durable Object
  alarms have a 15-minute wall-time limit.

Retrieval sources when a finding depends on exact limits, signatures, or APIs:

- [Workers limits](https://developers.cloudflare.com/workers/platform/limits/)
- [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/)
- [Context (ctx)](https://developers.cloudflare.com/workers/runtime-apis/context/)
- [Pages Functions API reference](https://developers.cloudflare.com/pages/functions/api-reference/)
- [Profiling CPU usage](https://developers.cloudflare.com/workers/observability/dev-tools/cpu-usage/)
- [Profiling in production](https://developers.cloudflare.com/workers/observability/profiling-in-production/)
- [Web Crypto](https://developers.cloudflare.com/workers/runtime-apis/web-crypto/)
- [How Workers works](https://developers.cloudflare.com/workers/reference/how-workers-works/)
- [Node.js compatibility](https://developers.cloudflare.com/workers/runtime-apis/nodejs/)

If this skill and the live docs disagree, trust the docs.

## Core Environment Constraints

- **V8 Isolates**: code runs in an isolate, not a Node container. Module-level
  code runs once per isolate and persists across warm invocations, so cheap
  immutable work can be reused. Isolates are not guaranteed long-lived and can
  be evicted. A single isolate can handle concurrent requests on one
  single-threaded event loop, and Cloudflare does not guarantee requests hit
  the same isolate. Use module scope for immutable compiled objects and
  read-only config, never for mutable request state, and do not rely on a
  module cache for correctness.
- **CPU vs. Wall Time**: time spent awaiting network I/O, storage reads, or
  database queries is wall time and does not count toward CPU time. Do not flag
  the wait itself as a CPU bottleneck. Focus on active, synchronous JavaScript:
  parsing, transforming, serializing, allocating, copying, hashing in JS, and
  loops. Work performed after an `await` still counts.
- **Startup Time**: hoisting work to module scope moves cost from every warm
  request to every cold start and counts against the 1-second startup limit.
  Hoist cheap reusable objects; move heavy initialization, schema generation,
  and large static parsing to build time or lazy initialization instead. Do not
  recommend hoisting heavy work without accounting for startup cost.
- **Configured Limit**: check the repo's Wrangler config for `limits.cpu_ms`
  and understand which plan the Worker runs on. Paid Workers can raise CPU time
  to 5 minutes, but raising the limit costs money and hides waste. State plan
  assumptions when the repo does not make them clear.

## Target Patterns to Flag & Optimize

### 1. Global Scope Misses

Cheap, immutable objects and data rebuilt inside the request handler instead of
at module scope. Each instance pays CPU on every request when it could be
created once per isolate:

- **Regex construction from strings** (`new RegExp("...")`) inside handlers for
  fixed patterns. Use a literal constant at module scope. `new RegExp(/.../)`
  is just an unnecessary wrapper around a literal; use the literal directly.
- **`Intl.*` object creation** (`new Intl.NumberFormat(...)`,
  `new Intl.DateTimeFormat(...)`) inside handlers. Create once at module scope
  and reuse.
- **Static JSON config parsing** inside handlers. Precompute at build time when
  large. A small parse can be hoisted, but watch the 1-second startup limit.
- **Small constant lookup tables** rebuilt per request. Define once at module
  scope or compute at build time. For large structures, do not add heavy top-level
  work; use a lazy once-per-isolate value, KV/R2, or build-time data instead.

```ts
// BAD: rebuilt on every request
export default {
  async fetch(request: Request) {
    const pattern = new RegExp("^v\\d+\\.\\d+\\.\\d+$");
    const formatter = new Intl.NumberFormat("en-US", {
      style: "currency",
      currency: "USD",
    });
    // ...
  },
};

// GOOD: cheap immutable objects created once per isolate
const VERSION_PATTERN = /^v\d+\.\d+\.\d+$/;
const CURRENCY_FORMATTER = new Intl.NumberFormat("en-US", {
  style: "currency",
  currency: "USD",
});

export default {
  async fetch(request: Request) {
    // use VERSION_PATTERN and CURRENCY_FORMATTER directly
  },
};
```

### 2. Memory Buffering & Deep Copying

Heavy allocations, deep clones, or loading whole payloads into memory. This
burns CPU on allocation and GC pressure and can hit the 128 MB isolate limit:

- **`structuredClone()`** on large objects. Prefer shallow copies or targeted
  field extraction.
- **`JSON.parse(JSON.stringify(obj))`** clone patterns. Same problem, worse
  performance.
- **Loading complete R2/KV payloads into memory** before processing. Use R2
  range reads, Web Streams (`ReadableStream` / `TransformStream`),
  `node:stream`, or `HTMLRewriter` for HTML. Stream data through instead of
  buffering.
- **Discarding response bodies without canceling them**. Call
  `response.body.cancel()` when you do not need the body, so memory is freed.
- **Unbounded collection growth or repeated copies**. Do not flag `.push()`
  itself; V8 arrays are dynamic. Flag total data volume, retained copies, and
  unbounded accumulation instead.

```ts
// BAD: buffers the whole body, then clones the parsed object
const data = await response.json();
const copy = structuredClone(data);

// BETTER: extract only needed fields without cloning
const { items } = await response.json();

// GOOD: stream through the body when you only pass data along or transform it
const reader = response.body!.getReader();
const decoder = new TextDecoder();
while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  const chunk = decoder.decode(value, { stream: true });
  // process chunk without buffering the full payload
}
```

### 3. JavaScript Crypto & Hashing

Pure JS implementations of cryptographic functions, hashing, or UUID generation.
The Web Crypto docs confirm native operations are significantly faster than
performing them purely in JavaScript:

- **Custom UUID generation** (`Math.random()` or timestamp based). Use
  `crypto.randomUUID()`.
- **Pure JS hashing** (custom SHA-256, MD5 implementations). Use
  `crypto.subtle.digest()`.
- **Manual HMAC**. Use `crypto.subtle.sign()` with the `HMAC` algorithm.
- **Streaming hashes that buffer the full input**. Use Cloudflare's
  `crypto.DigestStream(algorithm)` with a `ReadableStream` and await its
  `.digest` promise.
- **Constant-time comparison in JS**. Use `crypto.subtle.timingSafeEqual()`.
- **Custom base64 encoding/decoding**. Use `btoa()`/`atob()` or `Buffer`.
  Node.js `Buffer` and `node:crypto` are natively supported; `nodejs_compat` is
  on by default for compatibility dates on or after 2026-08-04. For compatibility
  dates from 2024-09-23 through 2026-08-03, enable the `nodejs_compat` flag.

```ts
// BAD: pure JS, burns CPU
function generateId() {
  return Date.now().toString(36) + Math.random().toString(36).substr(2);
}

// GOOD: native implementation
function generateId() {
  return crypto.randomUUID();
}
```

### 4. Blocking Iterations & Parsing

Dense synchronous work on large request data that blocks the single-threaded
event loop and consumes CPU:

- **Heavy nested loops** (O(n²) patterns) on request data. Use hash-map lookups
  or chunked processing where the data is large.
- **Repeated passes over large arrays**. Collapsing `.map().filter()` into a
  loop can reduce allocations, but V8 optimizes array methods well. Treat this
  as a low-severity optimization unless profiling shows cost or the input is
  large.
- **Large dynamic `JSON.parse()` calls**. Native `JSON.parse()` is fast, so do
  not recommend a pure-JS streaming JSON parser by default; it can cost more
  CPU. Enforce payload size limits, parse only needed fields, stream
  pass-through data with `TransformStream`/`HTMLRewriter`, or offload heavy
  parsing.
- **Regex on large strings**, especially catastrophic backtracking patterns.
  Bound input length and simplify the expression.

```ts
// Better when items is large and both steps are needed: single pass
const result: Array<{ id: string; total: number }> = [];
for (const item of items) {
  const total = item.price * item.qty;
  if (total > 0) result.push({ id: item.id, total });
}
result.sort((a, b) => b.total - a.total);
```

### 5. Response-Path Work & Deferred Execution

Non-critical work running before the response returns. This delays the response
without helping the user. Deferring with `ctx.waitUntil()` improves response
latency but does not reduce CPU time; the deferred work still counts toward the
invocation's CPU budget.

- **Analytics/logging calls** before returning a response. Use
  `ctx.waitUntil()` for work that finishes within the shared 30-second budget.
- **Cache updates** (writing to KV or Cache API after reading). Prefer
  `ctx.waitUntil()` for best-effort writes.
- **Notification/webhook sends** that do not affect the response. Use
  `ctx.waitUntil()`, or send to a Queue for reliable work or work that may
  exceed 30 seconds.
- **Audit log database writes**. Use `ctx.waitUntil()` for short best-effort
  writes; use a Queue when delivery matters or work may outlive the request.

```ts
// BAD: user waits for analytics to finish
export default {
  async fetch(request, env) {
    const data = await handleRequest(request, env);
    await env.ANALYTICS.write({ event: "page_view", url: request.url });
    return Response.json(data);
  },
};

// GOOD: response returns, analytics runs after via ctx.waitUntil()
export default {
  async fetch(request, env, ctx) {
    const data = await handleRequest(request, env);
    ctx.waitUntil(env.ANALYTICS.write({ event: "page_view", url: request.url }));
    return Response.json(data);
  },
};
```

In Pages Functions, `waitUntil` is a top-level property on the context object,
not `ctx.waitUntil()`:

```ts
export async function onRequest(context) {
  const { request, env } = context;
  const data = await handleRequest(request, env);
  context.waitUntil(env.ANALYTICS.write({ event: "page_view", url: request.url }));
  return Response.json(data);
}
```

Caveats from the current Context docs:

- All `waitUntil()` calls in a request share one 30-second post-response budget;
  unresolved promises are canceled. Use Queues for reliable or longer work.
- If you use `waitUntil()` only to emit logs or exceptions, prefer Tail Workers.
- Workers Analytics Engine does not need `waitUntil()`.
- If the client is still receiving a streaming response body, the invocation
  stays active without `waitUntil()`.
- Do not use `waitUntil()` to keep a Durable Object alive during normal request
  or RPC handling.

## Audit Process

1. **Identify Worker types and config**: locate Worker entrypoints, Pages
   Functions, Durable Objects, Cron Triggers, and Queue consumers. Check
   `wrangler.jsonc`/`wrangler.toml` for `limits.cpu_ms`, compatibility date,
   compatibility flags, and Cron schedules. Check whether handlers use the
   Worker module syntax (`fetch(request, env, ctx)`) or Pages Functions
   (`onRequest(context)`).
2. **Measure when possible**: start with `wrangler dev`, press `D` to open
   DevTools, and use the Profiler tab for CPU profiles. In production, capture
   CPU or Heap profiles from the dashboard (**Observability** > Flamegraph),
   the Cloudflare CLI (`cf workers versions profile latest-deployed --worker
   "$WORKER_ID" --duration-ms 5000 --profile-type cpu > worker-cpu.pprof`), or
   the API. Inspect Workers Logs invocation logs for CPU and wall time and Tail
   Workers/Logpush Workers Trace Events for per-invocation fields. Timers only
   increment on I/O in Workers for security reasons, so use the profiler rather
   than manual `performance.now()` instrumentation.
3. **Check startup**: run `wrangler check startup` when global scope looks heavy;
   verify `startup_time_ms` from `wrangler deploy` or `wrangler versions upload`.
4. **Scan all route handlers, loaders, and actions** for the target patterns.
5. **Trace data flow** to find full-payload buffering points where streaming,
   range reads, or targeted extraction would work.
6. **Check crypto and encoding patterns**: grep for `Math.random`, `Date.now()`
   used for IDs, custom hash functions, manual HMAC, and custom base64.
7. **Review iteration and parsing** on request data, especially large or
   untrusted payloads.
8. **Check post-response work**: find work before response return that can use
   `ctx.waitUntil()`, a Queue, or Tail Workers; note that `waitUntil()` does not
   save CPU.
9. **Consider legitimate remediations**: if the workload is genuinely heavy,
   state whether raising `limits.cpu_ms` (up to 300000 on Paid), using Workers
   Caching, or offloading to Durable Objects/Queues/chunked work is the better
   fix instead of pretending waste is free.

## Output Format

For every bottleneck found, provide:

1. **The exact file path and line numbers**, with the relevant code quoted
   inline (use your tool's file-citation syntax if it has one)
2. **A concise explanation of the cost** — why it is expensive in a V8 isolate,
   and whether it affects CPU time, startup time, memory, latency, or billing
3. **A refactored code block** using current Cloudflare-native APIs or
   optimized structural patterns
4. **Evidence status**: measured profile/log evidence, static code finding, or
   inference when tooling is unavailable

Organize findings by severity, using the configured CPU limit and measured
frequency rather than guesswork:

- **Critical**: likely to exceed the configured CPU limit under normal load
  (pure JS crypto on request data, huge synchronous loops, massive parsing)
- **High**: significant repeated CPU waste or memory cost (global scope misses
  on hot paths, deep cloning, full-payload buffering, startup risk near 1s)
- **Medium**: optimizable work or response-path issues that affect latency or
  cost, but not immediately close to the CPU limit (unbounded `waitUntil()`
  work, multi-pass loops on medium data)
- **Low**: micro-optimizations with no measured hot path or large input; note
  them as optional, not blockers

Do not list chained iterations in both Medium and Low. Treat `waitUntil()`
findings as latency/lifecycle findings, not CPU-limit savings.

End with a summary table of all findings sorted by severity.

## Related Skills

- **`cf-d1-audit`**: Run alongside this skill when the repo uses D1. Large or
  poorly-shaped query results show up in both audits — this skill flags the
  CPU cost of serializing/transforming them, `cf-d1-audit` flags the query
  patterns (N+1, missing indexes, unbatched round-trips) that produced them.
