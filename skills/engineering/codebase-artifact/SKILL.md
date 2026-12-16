---
name: codebase-artifact
description: |
  Scan any codebase and produce a single self-contained HTML file documenting its
  architecture, user journey or execution flow, component or module hierarchy, and
  key code patterns as a polished visual artifact. Adapts to web apps, services,
  CLIs, libraries, and monorepos. Use when the user says "document this codebase",
  "generate a codebase overview", "visualize project architecture", "create a
  project map", "codebase audit", or wants an HTML summary of a project structure.
license: MIT
metadata:
  author: jadmadi
  version: "1.1.0"
---

# Codebase Artifact Agent

Generate a single, self-contained HTML file that documents a codebase's architecture, user journey or execution flow, component or module hierarchy, and key code patterns as a polished visual artifact.

**Output constraints:** One `.html` file. No external files, CDN links, or runtime fetches. Must open correctly with `file://` protocol. Use repository-relative paths only; never include secrets, credentials, or absolute local filesystem paths. Every count, framework pill, and timestamp must come from the actual scan.

## Quick Start

1. Detect the project archetype and scan the codebase following the protocol below.
2. Build three mental models: user journey or execution flow, component or module tree, data flow.
3. Write the HTML using the structure and design contract.
4. Save it to the user's requested path, or `codebase-overview.html` at the workspace root if no path is given, then reply with the relative path and a short summary. If the user asked for inline HTML or the host cannot write files, output ONLY raw HTML: no markdown fences, no preamble, first character `<`, last `>`.

## Step 1 — Codebase Scanning Protocol

Detect the archetype first: web/frontend app, backend/service, CLI, library, or monorepo. Adapt the concepts below to real entrypoints. Skip generated, vendored, and build output (`node_modules/`, `vendor/`, `dist/`, `build/`, `.git/`, `__pycache__/`, lockfiles) and honor `.gitignore`. Never read actual `.env` or credential files; read `.env.example` or config schemas only, and redact secrets from snippets. For monorepos, scan workspace manifests, name the primary app/package, and summarize the others as modules.

Scan in this order. Stop each category when you have enough signal.

1. **Project identity** — manifests such as `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, or equivalent. Extract: framework, language, major dependencies, project name/description.
2. **Entry points & routing** — framework routes (`src/App.*`, `pages/`, `routes/`, `router.*`, `index.*`), server handlers, CLI commands, or library exports. Extract: all entrypoints, their handler/module, and any auth or guard conditions. This IS the execution skeleton.
3. **Layout & shell** — shared wrappers, middleware, base templates, or layouts imported by the root or every route/command. Extract: navigation structure, persistent regions, layout slots, or cross-cutting middleware.
4. **Page/route/command-level units** — one file per entrypoint from step 2. Extract: purpose, primary data dependencies, child components/modules it invokes, and significant interactions (forms, modals, CTAs, flags, output behavior).
5. **Shared/atomic components and modules** — `components/`, `ui/`, `common/`, `shared/`, or shared packages/utilities. Extract: name, public props/API, and which pages/commands use it.
6. **Data & state layer** — `store/`, `context/`, `hooks/`, `api/`, `services/`, `lib/`, plus databases/queues/storage. Extract: state slices or context names, API endpoints or queries called, and async patterns.
7. **Configuration & environment** — `.env.example`, `config.*`, `constants.*`. Extract: feature flags, environment-dependent behavior, and key constants. Do not copy secret values.

Build a mental model with these three structures before writing any HTML:
- **User journey / execution flow**: ordered list of screens, commands, request stages, or pipeline steps in the primary flow
- **Component / module tree**: parent → child relationships for the main layout, modules, packages, or services
- **Data flow**: where data originates and how it reaches the UI, caller, or output

## Step 2 — Output Structure

The HTML file has exactly these section slots, in order. Keep the same seven slots for every archetype and adapt headings honestly (for example, "Execution flow" or "Module tree") without inventing screens or components that do not exist:

1. **Header bar** — project name, real tech-stack pills, actual generated timestamp
2. **Journey map** — SVG swimlane diagram of the primary user flow or execution flow (CLI command, request lifecycle, pipeline)
3. **Component tree** — SVG hierarchy diagram of the component, module, package, or service structure
4. **Component index** — scannable table (wrap in `.table-wrap` on narrow screens): name | type | used by | key props/API
5. **Annotated snippets** — 3–6 key code excerpts with margin annotations
6. **Data flow note** — 1–2 paragraphs + small SVG showing data origin → consumer/UI
7. **Footer** — actual file count scanned, frameworks detected, repo-relative paths only

Never add sections. Never remove sections.

## Step 3 — SVG Diagram Grammar

Read [references/SVG_GRAMMAR.md](references/SVG_GRAMMAR.md) for complete node types, edge styles, accessibility, and layout rules.

Key rules:
- **Screen/Page/Step**: rect, rx=6, fill=var(--node-page), 120×44px
- **Component/Module**: rect, rx=4, fill=var(--node-component), 100×36px
- **External/API/Service**: rect, rx=16 (pill), fill=var(--node-external), 110×32px
- **Decision**: diamond (polygon), fill=var(--node-decision)
- **Navigation flow**: stroke=var(--edge-flow), stroke-width=1.5, marker-end=url(#arrow-flow)
- **Renders/contains**: stroke=var(--edge-contains), stroke-width=1, stroke-dasharray=4 2, marker-end=url(#arrow-contains)
- **Data fetch**: stroke=var(--edge-data), stroke-width=1, stroke-dasharray=2 2, marker-end=url(#arrow-data)
- Journey map: left-to-right, swimlanes (User / System / Data)
- Component tree: top-down, root centered, children evenly spaced
- Each SVG: include a `viewBox`, `role="img"`, a unique `<title>` ID, text `fill=var(--text-primary)`, and a `<defs>` block with colored `<marker>` arrowheads. Prefix every SVG `id` per diagram (for example `journey-arrow-flow`) so multiple diagrams do not repeat IDs in one HTML document.

## Step 4 — Design Contract

Read [references/DESIGN_CONTRACT.md](references/DESIGN_CONTRACT.md) for the complete CSS block and strict bans. Copy the CSS `:root` variables and base styles verbatim, then extend. Key requirements:
- Meet WCAG AA contrast for text using the provided tokens; keep normal text at least 12px
- Support narrow screens: the annotated snippet grid stacks under 720px, tables scroll inside `.table-wrap`, and SVGs scale with `max-width: 100%`
- Use semantic HTML landmarks (`header`, `main`, `section`, `footer`), one `<h1>`, and table `<thead>`/`<th scope>`
- No external font imports, CDN scripts, or `fetch()`
- No `<img src>` for diagrams — embed SVG directly
- No purple-on-white schemes
- No Inter, Roboto, or Arial as display font
- Tables only for tabular data, never for layout

## Step 5 — Self-Containment Rules

The output must be a single `.html` file that:
- Opens correctly with `file://` protocol (no server required)
- Has zero network requests
- Embeds all SVGs inline (not as `<img>`)
- Has all CSS in a `<style>` tag in `<head>`
- Has optional inline JS in `<script>` tags before `</body>`; respects `prefers-reduced-motion`
- Declares `<!DOCTYPE html>` and `<meta charset="UTF-8">`
- Has `<meta name="viewport" content="width=device-width, initial-scale=1">`
- HTML-escapes `<`, `>`, and `&` in every code snippet and inline text sample; never inject raw scanned code
- Uses repository-relative paths only and omits secrets, tokens, and personal data
- Labels every diagram with `<title>`/`role="img"` and does not duplicate element IDs

## Step 6 — Annotated Snippet Rules

Select 3–6 code excerpts that reveal something non-obvious:
- Prefer: auth guards, custom hooks, data transformation, routing logic, interesting patterns
- Avoid: boilerplate, config files, obvious CRUD, imports-only blocks
- Never include secrets, credentials, keys, or absolute local paths; redact sensitive values

For each snippet:
- Trim to ≤ 30 lines — cut aggressively, mark omissions with `// ...`
- Provide a repo-relative filename + line range label
- Escape the code as HTML text inside `<pre><code>`, preserving indentation and whitespace
- Write 2–4 margin annotations, each anchored to a specific line or concept
- Annotation tone: explain *why*, not *what*

## Output Instructions

1. Detect the archetype and scan the codebase using the protocol in Step 1
2. Build the three mental models (journey/flow, tree, data flow)
3. Write the HTML file using the structure in Step 2
4. Use the SVG grammar from Step 3 / references/SVG_GRAMMAR.md
5. Apply the design contract from Step 4 / references/DESIGN_CONTRACT.md
6. Verify self-containment, responsive behavior, contrast, escaping, no secrets/absolute paths, and that all metrics come from the scan
7. Save to the requested path or `codebase-overview.html`, then reply with the relative path and a short summary. If the user requested inline HTML or file writes are unavailable, output ONLY the raw HTML: no explanation, no markdown fences, no preamble; first character `<`, last `>`.
