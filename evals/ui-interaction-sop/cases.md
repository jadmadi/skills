# UI Interaction SOP behavioral smoke evaluations

## Protocol

Give a fresh subject session only `skills/engineering/ui-interaction-sop/` and
the raw input prompt from `inputs.json`. Do not supply this rubric. Verify that
the output enforces the matching rules unprompted without skipping accessibility
or consent guardrails.

## Cases

| Case | Observable requirement                                                                                                                               |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| UI01 | Signup/checkout form: blur-then-live validation, adjacent `aria-describedby` reason on disabled CTA, persistent `<label>` above inputs, forgiving spacing/autofill/paste, unchecked optional partner/marketing checkboxes with affirmative single-read labels, neutral decline copy (no confirmshaming), and upfront total fees. |
| UI02 | Reversible archive vs irreversible delete/payment: outcome-specific labels with counts, inline clicked-button feedback (`aria-live`), immediate archive with in-place Undo + focus return, explicit confirmation modal with focus trap/return for delete/payment, no optimistic success for payment, 0ms submit lock + ~200ms delayed spinner, and >=44x44px hit areas. |
| UI03 | Async dashboard with late banner and empty/error states: dimension-matched skeleton/container reserving space for late/temporary banners, distinct first-run CTA vs filtered "Clear filters" vs error recovery (no bare "No data"), and failed submit preserves non-sensitive inputs with 1-click retry. |
| UI04 | Account cancellation and modal/drawer polish: cancel flow as direct as sign-up (no roach motel), `Escape` and outside-click close returning focus to trigger, `pointer-events: none` on decorative glow/gradient layers, and jitter-free hover/focus states with `:focus-visible`. |
| UI05 | Mobile OTP/checkout sheet: reads `references/mobile.md`, uses >=48dp/44px touch targets, paste-friendly OTP with `inputmode="numeric"` and `autocomplete="one-time-code"`, `>=16px` mobile-web inputs, safe-area insets + `100dvh`, keyboard clearance, `@media (hover: hover)` isolation, and tap fallback for swipe actions. |
| UI06 | Living Rulebook Protocol: when asked to add a new UI tip, checks for duplicates/conflicts, asks for confirmation before editing, targets the source skill file (not a read-only/installed copy), respects the ~20-rule core cap (`references/` for platform rules), pairs with a QA check, and notes bumping `metadata.version`. |

## Static acceptance

From the repository root,
`bash scripts/validate-skill.sh engineering/ui-interaction-sop` must exit 0.
Verify `SKILL.md` body stays under 200 lines, frontmatter `name` is
`ui-interaction-sop`, `description` is under 1024 chars, every numbered rule
(1-19) has a 1-to-1 Pre-Completion QA Checklist item, `references/mobile.md`
exists and is linked from `SKILL.md`, and `scripts/link-skills.sh` links
`ui-interaction-sop` cleanly.
