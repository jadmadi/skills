---
name: adoo
description: Structured problem-solving via the ADOO method (Assess, Deconstruct, Organize, Optimize). Invoke with /adoo followed by a task, bug report, feature request, or problem description. Use when the user types "/adoo" or "use ADOO", or when tackling complex bugs, multi-step refactors, unclear requirements, production incidents, performance investigations, or any task where jumping straight to implementation feels risky — especially when a problem spans multiple files/systems and the root cause is unknown.
license: MIT
metadata:
  author: jadmadi
  version: "1.3.0"
---

# ADOO: Assess, Deconstruct, Organize, Optimize

A four-stage problem-solving framework. Run stages in order. Do not skip ahead. Each stage produces an artifact the next stage depends on.

## Command usage

```
/adoo {task or bug report or feature request or problem description}
```

If the host does not support typing `/adoo` as a slash command, invoke the skill naturally by saying "use ADOO" with the task.

When invoked with a task, treat the user's input as the problem statement seed. Start at stage 1 (Assess) immediately. Do not ask for permission to begin. Do not restate the framework. Just run it.

If invoked without a task (`/adoo` alone), ask the user what they want to work on.

At each stage transition, print a brief summary of findings before proceeding. This gives the user a chance to correct course before you commit to the next stage. If working on a complex issue or across multiple sessions, consider recording these stage outputs in a persistent artifact (e.g., `adoo_run.md`) to maintain state. Keep that artifact out of version control or clean it up unless the user asks for it to be committed.

## When NOT to use

- Single-file change with obvious solution
- Trivial formatting or rename
- Task you've done identically before in this codebase

## The four stages

### 1. Assess

Gather data before forming opinions. Output: a written problem statement.

- If dealing with a bug, reproduce the issue reliably (if you can't, say so). If dealing with a feature or refactor, define the explicit acceptance criteria.
- Read the actual code, logs, and error messages. Do not rely on summaries from others or prior context.
- For bugs, identify symptoms (what the user sees) vs root cause (what's actually broken). For features, contrast current state vs desired state.
- State assumptions explicitly. Mark each as "verified" or "unverified." **Cite your evidence for "verified" assumptions (e.g., "verified - tested in terminal").**
- Write a one-sentence problem statement. For bugs: "X happens because Y, confirmed by Z." For features or refactors: "Current X needs to become Y so Z, confirmed by acceptance criteria W."

Print the problem statement before moving to stage 2.

Checklist before moving on:
- [ ] Bug reproduced, or feature/refactor acceptance criteria explicitly defined
- [ ] Read the actual source files involved (not summaries)
- [ ] Symptoms distinguished from root cause (or current vs desired state)
- [ ] Assumptions marked verified/unverified, with cited evidence for verified ones
- [ ] Problem statement written

### 2. Deconstruct

Break the problem into independent parts you can analyze separately. Output: a list of components.

- Split by system boundary (frontend, backend, database, external API).
- Split by lifecycle (load, parse, validate, persist, respond).
- For each component, ask: could this be the failure point or required change surface? What would prove or disprove it?
- Identify what you don't know. Those are investigation tasks, not guesses.

Print the component list before moving to stage 3.

Checklist before moving on:
- [ ] Problem split into meaningful components along real boundaries (not just an arbitrary count)
- [ ] Each component has a yes/no test ("is this the failure point or gap?")
- [ ] Unknowns listed explicitly

### 3. Organize (Critical Path Isolation)

Map how the components interact to isolate the fault or gap. Output: a dependency graph or ordered sequence.

- Order components by data flow: what happens first, what depends on what.
- Identify the critical path: the minimum chain of components that must all work for the feature to work.
- Mark each component as: working, broken, or unknown. **You must cite the evidence for "working" or "broken" components (e.g., "working - covered by passing test X" or "working - manually verified via curl").** For features or refactors, treat "broken" as the missing or wrong behavior (gap) that blocks the desired state.
- The failure point or change target lies in a "broken" or "unknown" component on the critical path. Treat components off the critical path or marked "working" as lower priority, not automatically ruled out: a "working" component can still fail at an unverified interface boundary.

Print the ordered component map with labels before moving to stage 4.

Checklist before moving on:
- [ ] Components ordered by data flow
- [ ] Critical path identified
- [ ] Each component labeled working/broken/unknown with cited evidence for working/broken
- [ ] Root cause or change target narrowed to one or two components

### 4. Optimize

Implement and verify. Output: the fix plus evidence it works.

- For each candidate root cause or change target from stage 3, propose the smallest fix that addresses it. No speculative refactors.
- If multiple fixes are possible, pick the one with the smallest blast radius.
- **Apply domain audit knowledge during implementation, not after.** If this task touches a domain where a dedicated audit skill exists and is available (e.g., `cf-cpu-audit` for Cloudflare Workers CPU patterns, `cf-d1-audit` for D1 query/billing patterns), apply that skill's checklist *while writing the fix* — don't save it for a separate post-implementation audit pass. The rules are cheaper to follow while writing than to retrofit after. If no audit skill applies to this domain, skip this step silently.
- Before implementing, state one concrete way this fix could fail, regress, or add debt — then address it or explicitly accept the risk. A fix with no identified downside usually means insufficient scrutiny, not a risk-free fix.
- Implement the fix.
- Verify: reproduction case or acceptance criteria now pass, existing tests pass, no new errors introduced. If verification was manual (a curl command, a manual click-through), promote it to an automated regression test — a fix checked once by hand isn't verified, it's hoped for. If automation is genuinely not possible, record why and the exact manual check.
- If the root cause was a wrong assumption written down somewhere (a comment, README, AGENTS.md), correct it. Otherwise the next session inherits the same mistake.
- If the fix doesn't work, return to stage 3 with the new information. If the original problem statement or component map is invalidated by new findings, roll all the way back to stage 1. Do not pile on more changes hoping one sticks.

Checklist before done:
- [ ] Smallest sufficient fix implemented
- [ ] Domain audit rules applied during implementation (if a relevant audit skill exists for this domain)
- [ ] One failure mode of the fix identified and addressed or explicitly accepted
- [ ] Reproduction case or acceptance criteria verified and captured as an automated regression test (or documented why that isn't possible here)
- [ ] Existing tests pass
- [ ] No unrelated changes introduced
- [ ] Any documentation that stated the wrong assumption corrected (if applicable)
- [ ] If fix failed, rolled back to stage 3 (or stage 1) instead of patching forward

## Worked Example

**1. Assess**: "Login returns 500 in staging. Logs show `Connection refused` from the auth API to the DB at db.internal:5432. Problem statement: Login fails because the auth API cannot reach the DB, confirmed by backend logs and the failing request."
**2. Deconstruct**: Components: 1. Frontend form, 2. Auth API, 3. DB network path, 4. DB service. Unknowns: whether the Worker subnet can reach port 5432, whether the DB accepts connections.
**3. Organize**: Critical path: Form -> Auth API -> DB network -> DB service. Labels: Form (working - valid request reaches API per access log), Auth API (working - receives request and logs connection error), DB network (broken - TCP connection refused from Worker runtime; DB reachable from local network), DB service (working - accepts local connections). Change target: DB network path.
**4. Optimize**: Add the missing private-network firewall rule allowing TCP 5432 from the Worker subnet to the DB host. Pre-mortem failure mode: a broad 0.0.0.0/0 rule would expose the DB, so scope it to the app subnet and port. Verify: login succeeds and existing auth tests pass. Add a staging deploy smoke check for DB connectivity (or document why local automation cannot cover cloud firewall state) and correct the network runbook that omitted the rule.

## Anti-patterns

- Skipping Assess to jump to a fix. You'll fix the symptom, not the cause.
- Deconstructing without reading the actual code. You'll invent components that don't exist.
- Implementing multiple fixes at once. If it works you won't know which one mattered, and if it breaks you won't know which one caused it.
- Moving to Optimize with "unknown" components on the critical path. Investigate first.
- Asking permission between every stage. Print findings and proceed unless the user interrupts.
- Fixing the bug but leaving the reproduction case as a one-off manual check. The next regression goes uncaught.
- Treating a "working" label as proof that a component cannot be involved. Boundary and integration failures hide behind working units.
- Using bug-only problem statements or "broken" labels for feature and refactor work. Map them to current-vs-desired state and gaps.
