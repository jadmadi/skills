# Changelog

Per-skill changes. Repo-level milestone tags (`v1.0.0`, etc.) mark release points where the collection as a whole is in a shippable state; per-skill tags (`adoo@1.1.0`, etc.) track individual skill versions and match the `metadata.version` field in each `SKILL.md`.

## cofounder

### 1.2.0 — 2026-11-24

- Added goal-mode routing (`money`, `open_source`, `fun`) and a three-fact clarity gate to `references/start.md` so open-source tools and side projects are evaluated on adoption or appeal instead of SaaS pricing, using observable situation anchors rather than synthetic scores.
- Added Gate 3 (manual-first concierge check and day-one pricing check for commercial builds) in `SKILL.md`, `references/build.md`, and `references/sell.md`.
- Added behavioral smoke cases `C07` and `C08` in `evals/cofounder/`, and documented why external hosted/unlicensed eval repos (`monteduro/killmyidea` API, `jadmadi/skills-1`) stay out of scope in `.out-of-scope/cofounder-external-evals.md`.

### 1.1.0 — 2026-11-17

- Added explicit bare `/cofounder` repo-first flow: extract and state the inferred business idea and stage from repo files first, grill 2-3 crystallization questions with `Recommendation:` defaults, and offer tailored next `/cofounder` routes.

### 1.0.0 — 2026-11-17

- Initial release. Turns the founder playbook (Start, Build, Sell, Scale) into an active `/cofounder` copilot with workspace-first fact inspection, frontier grilling (`Q1`/`Q2` rounds with `yes`-acceptable recommendations), stage-matched structured thinking, 8 hard pushback gates, and 4 on-demand reference playbooks (`start.md`, `build.md`, `sell.md`, `scale.md`).
- Added behavioral smoke evals at `evals/cofounder/cases.md` and `evals/cofounder/inputs.json`.

## structured-thinking

Unreleased, 2026-10-14.

- Added 25 independently installable named method skills, including
  st-six-hats, with a source-sync generator and drift checks. Shortened all method
  names to st-* on 2026-10-15 for easier CLI invocation.

- Added one portable entrypoint and 25 method guides for grounded decisions, diagnosis,
  prioritization, systems analysis, and communication.
- Added installation guidance, framework and boundary cases, native-host smoke receipts,
  and controlled baseline comparisons. Evidence limits are recorded with the results.

## adoo

### 1.2.0 — 2026-07-09

- Added persistent-state guidance for complex or multi-session runs: record stage outputs in an artifact such as `adoo_run.md`.
- Expanded Assess to handle features and refactors explicitly: define acceptance criteria and contrast current vs desired state.
- Replaced the arbitrary "3+ components" rule with splitting along real boundaries.
- Required evidence citations for verified assumptions and for "working"/"broken" component labels; framed Organize as Critical Path Isolation.
- Allowed rollback to stage 1 when new findings invalidate the problem statement or component map; added the worked login example.

### 1.3.0 — 2026-12-16

- Clarified invocation across hosts: `/adoo` where slash commands exist, or natural-language "use ADOO" elsewhere. Added guidance to keep persistent run artifacts out of version control unless requested.
- Extended the problem-statement formula, decomposition test, component labels, verification, and checklists to cover features and refactors as explicitly as bugs; added checklist items for cited assumption evidence and critical-path labels.
- Softened critical-path isolation: "working" and off-path components are lower priority, not automatically ruled out, because interface and boundary failures can hide there. Added matching anti-patterns.
- Reworked the worked example to show unknowns, a concrete pre-mortem failure mode, scoped verification, and documentation correction. Added a manual-verification fallback when automation is genuinely impossible.

### 1.1.0 — 2026-07-07

- Added "apply domain audit knowledge during implementation, not after" to the Optimize stage. If the task touches a domain where a dedicated audit skill exists and is available (e.g. `cf-cpu-audit`, `cf-d1-audit`), apply that skill's checklist while writing the fix rather than saving it for a separate post-implementation audit pass. Conditional, not hard-wired — skips silently when no audit skill applies.
- Added matching checklist item to Optimize.

### 1.0.0 — 2026-07-06

- Initial public release. Four-stage framework (Assess, Deconstruct, Organize, Optimize) with stage-transition summaries, checklists, and anti-patterns. Includes pre-mortem step in Optimize (state one way the fix could fail before implementing), regression-test promotion (manual reproductions become automated tests), and doc-correction step (fix wrong assumptions written in comments/READMEs/AGENTS.md).

## cf-cpu-audit

### 1.1.0 — 2026-12-16

- Updated against live Cloudflare docs (checked 2026-12-16): CPU limits now cover Free 10 ms, Paid default 30s with a 5-minute maximum via `limits.cpu_ms`, Paid Cron Trigger limits, Error 1102/`exceededCpu`, and CPU billing (30M CPU-ms included, $0.02 per extra million).
- Added the 1-second Worker startup time limit (Error 10021, `wrangler check startup`, `startup_time_ms`) and reframed global-scope advice so heavy initialization moves to build time or lazy paths instead of module scope.
- Fixed handler examples: Workers use `fetch(request, env, ctx)`; Pages Functions use top-level `context.waitUntil()`, not `ctx.waitUntil()`. Reframed `waitUntil()` as latency/lifetime work (shared 30-second post-response budget; CPU still counts) and added Queues, Tail Workers, and Analytics Engine guidance.
- Added current profiling workflow: local DevTools profiler, production CPU/Heap profiles from the dashboard, CLI, or API, Workers Logs, and startup profiling; added isolate eviction and mutable-global-state caveats.
- Added native APIs and memory details: `crypto.DigestStream`, `crypto.subtle.timingSafeEqual`, `response.body.cancel()`, 128 MB isolate memory, `TransformStream`/`HTMLRewriter`. Removed unsupported pre-sized-array and streaming-JSON-parser advice; fixed duplicate severity classification for chained iterations and added retrieval sources.

### 1.0.0 — 2026-07-06

- Initial public release. Scans Cloudflare Workers repos for CPU-time-consuming patterns: global scope misses, memory buffering, pure-JS crypto, blocking iterations, missing `waitUntil()` deferral. Agent-agnostic citation syntax (no Devin-specific `<ref_snippet>` tags).

## cf-d1-audit

### 1.1.0 — 2026-12-16

- Updated against live Cloudflare docs (checked 2026-12-16): added current D1 limits including the 50 MB query result cap (enforced 2026-11-04), 2 MB row size, 100-column cap, account storage and database limits, batch query-count rules, and database pricing; added `meta.rows_read` / `meta.rows_written` measurement guidance.
- Fixed API guidance: `db.batch([...])` takes an array argument, counts as one query against invocation limits, must resolve within 30 seconds, and rejects transaction-control SQL; `.run()` and `.all()` are aliases; `.first()` needs an explicit `LIMIT 1`; `.raw()` returns row arrays with optional `{ columnNames: true }`; `.exec()` is for maintenance or one-shot jobs only. Added the `json_each()` bound-parameter pattern.
- Corrected read replication guidance: enable and check it at the database level via dashboard/CLI/REST, not Wrangler config; the Sessions API is required for replicas, defaults to `first-unconstrained`, supports `first-primary` and bookmarks, and exposes `meta.served_by_region` / `meta.served_by_primary`.
- Added index verification and measurement workflow: `EXPLAIN QUERY PLAN`, `PRAGMA optimize`, `cf d1 insights` / `wrangler d1 insights`, `events.d1Queries`, composite and partial index caveats, and direct reference links in place of MCP-only steps.
- Added atomic upserts (`ON CONFLICT`), conditional `UPDATE ... WHERE ... RETURNING`, idempotent retry guidance for ambiguous write timeouts (unique `idempotency_key` and automatic read-retry differences), and batch caveats for branching reads via Durable Object `transactionSync()`.

### 1.0.0 — 2026-07-06

- Initial public release. Scans Cloudflare Workers repos for D1 patterns that inflate billing (Rows Read / Rows Written), risk timeouts, or cause consistency bugs: missing indexes, N+1 queries, unbatched round-trips, wildcard SELECTs, wrong extraction methods, read-after-write hazards.

## codebase-artifact

### 1.1.0 — 2026-12-16

- Generalized scanning and output for non-UI codebases: detect web app, service, CLI, library, or monorepo archetypes; map journey/component concepts to execution flows and module/service trees; skip generated, vendored, and build files; honor ignore rules and never read real `.env` or credential files.
- Added default file delivery: save to the user's path or `codebase-overview.html`, keep the inline raw-HTML fallback, use repository-relative paths only, and forbid secrets, absolute local paths, or invented metrics.
- Fixed accessibility and responsive gaps in the design contract: raised `--text-muted` from #6b7591 to #9aa5bf for WCAG AA contrast, added responsive snippet stacking under 720px, table scroll wrapper, SVG scaling, focus styles, semantic landmarks, and 12px minimum text sizes.
- Fixed SVG grammar: labels now specify `fill=var(--text-primary)` instead of defaulting to black on dark nodes; added colored arrowheads per edge type, unique IDs across multiple diagrams, `viewBox`, `role="img"`, and title accessibility.
- Added HTML escaping for snippets, redaction rules, and a verification step covering self-containment, responsive behavior, contrast, escaping, and real scan metrics.

### 1.0.0 — 2026-05-11

- Initial release. Scans a codebase and produces a single self-contained HTML file documenting architecture, user journey, component hierarchy, and key code patterns. Includes `references/DESIGN_CONTRACT.md` and `references/SVG_GRAMMAR.md`.

## pre-flight-check

### 1.1.0 — 2026-12-16

- Corrected outdated SQLite/D1 `RETURNING` guidance: current SQLite and Cloudflare D1 support `RETURNING`, including atomic `INSERT ... ON CONFLICT ... RETURNING` and `UPDATE ... WHERE ... RETURNING`. Inspect generated SQL and ORM version before assuming unsupported; prefer atomic `RETURNING` or batch write+read over split write-then-read, which adds a round trip and race.
- Refined batch semantics: keep one all-or-nothing batch only when every statement must commit together; split into small independent batches or per-item operations when partial success should be preserved.
- Added scope and execution guidance: skip docs-only/static changes, inspect the diff first, and report pass/fail/not-applicable with evidence. Clarified lint policy, error-path envelope checks, framework route-precedence caveat, schema type/nullability checks, count query filter/tenant scope, and safe post-deploy test data.
- Updated common bug patterns: replaced the unrelated avatar fallback row with the all-or-nothing batch failure pattern and refreshed the ORM `RETURNING` row.

### 1.0.0 — 2026-07-06

- Initial public release. Pre-commit / pre-deploy checklist for backend and full-stack changes: typecheck/lint gates, API response envelope consistency, route ordering, schema/column verification, mutation return-value checking, frontend/backend validation alignment. Genericized from a project-specific checklist.

## us-incorporation

### 1.0.0 — 2026-11-24

- Initial release. Thin, portable `/us-incorporation` workflow wrapping upstream `General-Legal/agent-operated-company` templates and `manifest.json` without vendoring legal `.docx` files. Includes entity triage (LLC vs C-corp), five hard safety gates (legal disclaimer, human filing approval, free `irs.gov` EIN, separate bank account shield, and vesting/83(b)/non-U.S. counsel escalation), and optional attorney-reviewed MCP setup.
- Added behavioral smoke evals at `evals/us-incorporation/cases.md` and `evals/us-incorporation/inputs.json`.

## ui-interaction-sop

### 1.1.0 — 2026-12-26

- Added Section 5 ("Honest UI & Consent (Anti-Dark Patterns)") with Rules 12-15 covering neutral decline/opt-out copy (no confirmshaming), affirmative single-read checkbox/toggle labels (no double-negative trick questions), opt-in defaults for non-essential consents, data sharing, marketing, and paid add-ons (no pre-ticked boxes), and direct exit/cancel parity with upfront pricing (no roach-motel obstruction or hidden costs).
- Added Section 6 ("Input Ergonomics, Overlays & Focus") with Rules 16-19 covering forgiving input parsing with semantic `type`/`autocomplete`/`inputmode` and paste support, persistent visible `<label>` elements above inputs, keyboard-escapable overlays with trigger focus return and `pointer-events: none` on decorative layers, and jitter-free hover/focus states.
- Refined Rules 2, 9, and 10 (and matching QA checks) for conditional disabled preconditions, temporary UI layout shifts, and full-header clickable disclosure/dropdown targets; added matching QA checklist items for all 19 rules and documented the ~20-rule core cap in the Living Rulebook Protocol.
- Added on-demand mobile interaction guide at `references/mobile.md` (safe areas/`100dvh`, keyboard clearance/`>=16px` web inputs, hover isolation/tap lag, edge-swipe safety, and flaky-network draft preservation) and behavioral smoke evals at `evals/ui-interaction-sop/cases.md` and `evals/ui-interaction-sop/inputs.json`.
- Expanded frontmatter `description` triggers and attribution (Eleni Chasioti, Deceptive Design, GOV.UK Design System, Adam Silver, Baymard Institute, Rauno Freiberg, and W3C ARIA APG).

### 1.0.0 — 2026-12-16

- Initial release: living 11-rule Do/Don't UI interaction rulebook with matching pre-completion QA checklist, covering validation timing, disabled-button guidance, failed-submit retention, outcome-specific labels, inline feedback, inline Undo vs confirmations, optimistic updates, delayed passive spinners with submit locking, dimension-matched skeletons, hit target sizing, and empty-state variants.
- Hardened rules for accessibility and safety: `aria-describedby` and live-region announcements, focus management and return, accessible busy states, sensitive-field retention exemptions, framework-neutral CSS logical hit-target sizing, in-flight guards with server idempotency, and empty-state distinctions for filtered, error, loading, and permission states.
- Living Rulebook Protocol now requires confirmation before editing, editing the source skill file rather than a read-only or installed copy, duplicate/conflict handling, a matching checklist item, and a `metadata.version` bump. Attribution: Eleni Chasioti.

## Repo milestones

### v1.1.0 — 2026-12-16

Refreshed the collection: audited `adoo`, `cf-cpu-audit`, `cf-d1-audit`, `codebase-artifact`, and `pre-flight-check`; versioned `ui-interaction-sop` with accessibility and safety guardrails; and synced catalog and project metadata. Also includes `cofounder`, `structured-thinking` (25 `st-*` methods), and `us-incorporation` added since v1.0.0.

### v1.0.0 — 2026-07-07

Initial public release of the skills collection. 5 skills (adoo, cf-cpu-audit, cf-d1-audit, codebase-artifact, pre-flight-check) organized into `engineering/` and `cloudflare/` buckets. Published to [skills.sh/jadmadi/skills](https://skills.sh/jadmadi/skills). MIT licensed. Repo structure and conventions adapted from [mattpocock/skills](https://github.com/mattpocock/skills).
