---
name: ui-interaction-sop
description: "Living Do/Don't UI craft and interaction SOP for interactive forms, buttons, validation, async loading states, hit targets, empty states, honest consent UI (anti-dark patterns), input ergonomics, and keyboard/focus overlays. Use whenever building, reviewing, or refining interactive web or mobile UI components, forms, opt-in flows, or async user flows, or when the user adds a new UI interaction tip to extend this rulebook."
license: MIT
metadata:
  author: jadmadi
  version: "1.1.0"
---

# UI Craft & Interaction SOP

Follow these rules whenever building or modifying interactive UI components, forms, and async flows.

Building for mobile (iOS, Android, React Native, or mobile web)? Also read [references/mobile.md](references/mobile.md).

## Living Rulebook Protocol

Rules are concise Do/Don't pairs (1-2 lines each). Keep the core rulebook lean (~20 universal rules) and place platform-specific rules in `references/`. When the user shares a new UI tip, confirm before editing, edit the source skill file rather than a read-only or installed copy, merge duplicates or conflicts instead of appending blindly, add the next numbered rule to the matching section with one matching QA check, and bump `metadata.version`.

## 1. Forms & Validation

### Rule 1: Validate on blur, then live on change
- **Do:** Wait until a field loses focus (`onBlur`) before showing its first validation error, but skip fields the user has not touched. Once a field is in an error state, switch to live validation (`onChange`) so the error clears the moment input becomes valid; debounce any async/server-backed check.
- **Don't:** Show validation errors while the user is still typing their first attempt, or fire network validation on every keystroke.

### Rule 2: Explain disabled submit/action buttons
- **Do:** Whenever a button is disabled due to missing/invalid input or unmet preconditions (e.g., permissions, state rules, configurator constraints), render a 1-line helper adjacent stating the exact requirement (e.g., *"Enter a password to continue"*), linked via `aria-describedby` and announced through a live region. Keep the control discoverable (focusable `aria-disabled` or validation message) so keyboard and screen-reader users learn why; clear the helper once met.
- **Don't:** Leave a button greyed out with no visible or announced explanation of why it cannot be clicked.

### Rule 3: Preserve input on failed requests
- **Do:** On submission failure, keep non-sensitive form values intact, state what actually happened without claiming storage unless a draft persisted (e.g., *"Couldn't send. Your message is still here."*), and turn submit into a 1-click *"Try again"*. Exempt passwords, card/CVV, and other sensitive fields from retention.
- **Don't:** Clear or reset form fields after a network or server error, or promise *"saved"* when only the DOM still holds the value.

## 2. Buttons, Actions & Feedback

### Rule 4: Use outcome-specific button labels
- **Do:** Name the exact action and object — including counts when relevant (e.g., *"Send 3 invites"*, *"Delete 12 files"*, *"Publish post"*). Use destructive styling for irreversible deletions.
- **Don't:** Use generic labels like *"Submit"*, *"Confirm"*, or *"OK"* that force the user to re-read the dialog.

### Rule 5: Show feedback where the click happened
- **Do:** For direct button actions (e.g., copy link, save), reflect the result inline on the clicked button itself (e.g., *"Copy link"* → *"✓ Copied!"*, revert after ~2s) and announce it through an `aria-live` status region; mark decorative icons `aria-hidden`.
- **Don't:** Rely solely on a distant corner toast far from the user's focal point.

### Rule 6: Prefer inline Undo over confirmation modals for reversible actions
- **Do:** For reversible actions (e.g., archive, dismiss, remove from list), execute immediately on click and replace or annotate the affected item in place with a 1-click *"Undo"*. Return focus to the restored item, announce the change, and keep Undo reachable long enough to act.
- **Don't:** Interrupt reversible actions with *"Are you sure?"* confirmation modals. Keep confirmation dialogs strictly for irreversible or high-stakes actions (payments, order cancellation/rejection, account deletion, admin overrides), trap focus while open, and return focus to the trigger on close.

## 3. Async States, Loading & Stability

### Rule 7: Use optimistic updates only for low-stakes, high-success actions
- **Do:** For low-risk, high-success mutations (e.g., likes, toggles, bookmarks, UI filters), update the UI immediately on click. If the request fails, visibly roll back to the previous state and show a concise inline error announced via a live region (e.g., *"Couldn't like. Undone."*); serialize rapid repeats so responses cannot apply out of order.
- **Don't:** Block low-risk toggles behind a spinner — and **never** show optimistic success for financial, billing, order state-machine, or privileged admin mutations before a confirmed 2xx server response.

### Rule 8: Delay passive spinners by ~200ms (still lock submits at 0ms)
- **Do:** Wait ~200ms before rendering a loading spinner on page/list fetches so fast requests (<200ms) transition straight to content without flicker. Lock submissions at `0ms` with an in-flight request guard and server-side idempotency, and expose `aria-busy`/busy text — client disabling alone does not stop Enter or retry duplicates.
- **Don't:** Flash a spinner at `0ms` for fast reads, or leave submit actions clickable while an async mutation is in flight.

### Rule 9: Prevent layout shift with dimension-matched skeletons
- **Do:** Reserve exact vertical/horizontal space up front using responsive skeletons or fixed containers for async or temporary UI (banners, inline alerts, cards, list items) so existing interactive controls never shift when content appears or disappears; check narrow and wide widths.
- **Don't:** Inject or dismiss async/temporary UI above buttons or clickable elements without reserved space.

## 4. Targets & Empty States

### Rule 10: Enforce minimum 44x44px (web) / 48dp (mobile) hit areas
- **Do:** Keep icon visuals compact, but expand the interactive hit target (via padding or pseudo-elements) to at least `44x44px` using `min-inline-size: 44px; min-block-size: 44px` on web (Tailwind: `min-w-11 min-h-11`), or `48dp` on mobile. For dropdowns, accordions, and disclosures, make the entire trigger row or header clickable, not only a corner arrow.
- **Don't:** Bind click/tap targets strictly to small icon bounds (e.g., 16-28px) or a tiny corner chevron on an expandable control.

### Rule 11: Design empty states to guide the next step
- **Do:** Distinguish empty states: first-run or empty-collection views include a visual/icon cue (decorative icons `aria-hidden`), clear title, 1-line explanation, and a primary CTA to add the first item; filtered/search-empty views offer *"Clear filters"*; error, loading, and no-permission views show the matching message and recovery action instead of an empty CTA.
- **Don't:** Render bare *"No data"* or blank containers, or show an empty-state CTA before loading or errors resolve.

## 5. Honest UI & Consent (Anti-Dark Patterns)

### Rule 12: Keep decline and opt-out copy neutral (no confirmshaming)
- **Do:** Write decline, dismiss, and cancel actions in plain, respectful language (e.g., *"No thanks"*, *"Not now"*, *"Skip"*) with clear visual contrast and keyboard/screen-reader focusability.
- **Don't:** Use guilt-tripping, sarcastic, or self-deprecating opt-out copy (e.g., *"No thanks, I don't like saving money"*) or visually bury the decline option to pressure users into accepting.

### Rule 13: Write consent and preference labels affirmatively (no trick questions)
- **Do:** Phrase checkboxes, toggles, and opt-in labels in plain, direct, affirmative language where checked/on clearly means *"yes, do this"* (e.g., *"Email me marketing updates"*), unambiguous in a single read and programmatically tied to its `<label>`.
- **Don't:** Use double negatives, inverted opt-out wording, or flipped polarity (e.g., *"Untick this box if you would prefer not to stop receiving emails"*) that forces users to re-read or tricks them into the opposite choice.

### Rule 14: Default optional consents and add-ons to off (no pre-ticked boxes)
- **Do:** Leave non-essential consents, marketing opt-ins, third-party data sharing, and paid add-ons unchecked/off by default so defaults favor user privacy and require explicit opt-in; preserve existing user choices only when editing saved preferences.
- **Don't:** Pre-tick checkboxes or pre-enable toggles that benefit the business over the user (e.g., pre-checked *"Share my data with partners"* or newsletter sign-ups during onboarding or checkout).

### Rule 15: Match exit and cancel ease to entry ease (no obstruction or hidden costs)
- **Do:** Make cancelling a subscription, revoking consent, unsubscribing, or deleting an account as discoverable and direct as signing up; show full pricing, taxes, and fees up front before final checkout, and respect dismissed prompts.
- **Don't:** Trap exits behind hidden menus or forced support calls (roach motel), reveal surprise fees only at the final payment step, or nag users repeatedly after they say no.

## 6. Input Ergonomics, Overlays & Focus

### Rule 16: Tolerate formatting variations and preserve autofill
- **Do:** Trim surrounding whitespace and accept common separators (spaces, hyphens, parentheses) in phone numbers, postal codes, and card numbers; set semantic `type`, `autocomplete`, and `inputmode` attributes so password managers, autofill, and the right keypad work.
- **Don't:** Reject valid input over harmless spaces/hyphens, block pasting into password, OTP, or confirmation fields, or break native browser/OS autofill with rigid input masks.

### Rule 17: Keep field labels permanently visible outside inputs
- **Do:** Render a persistent, programmatically linked `<label>` above each input and place required format hints inline; reserve `placeholder` strictly for optional non-essential examples.
- **Don't:** Rely on `placeholder` text, floating labels, or hover-only tooltips as the sole label or format instruction (they vanish on entry and fail touch and screen-reader scanning).

### Rule 18: Keep overlays keyboard-escapable and pointer-safe
- **Do:** Support `Escape` and backdrop/outside dismissal on non-blocking modals, drawers, and popovers, return focus to the invoking trigger on close, and apply `pointer-events: none` to decorative glows, gradients, or overlays so they never block clicks.
- **Don't:** Trap keyboard focus inside dialogs without an escape path, drop focus to `<body>` on close, or let decorative layers intercept pointer events.

### Rule 19: Keep hover, focus, and selected states free of layout jitter
- **Do:** Reserve border width, shadow space, or icon slots up front so hover, focus, active, and selected styles never shift neighboring elements; pair interactive controls with clear `:focus-visible` outlines that do not shift layout.
- **Don't:** Change `font-weight`, add borders, or alter padding on hover/focus in ways that cause buttons, tabs, or nav items to jump.

---

## Pre-Completion QA Checklist

Before marking any UI task complete, verify:
- [ ] **Validation:** Errors trigger on `blur` for touched fields, then clear live on `change` once flagged; async checks are debounced.
- [ ] **Disabled states:** Every disabled button has adjacent helper text stating the missing input or unmet precondition, linked/announced for assistive tech.
- [ ] **Error recovery:** Failed form submissions retain non-sensitive input, say what actually happened, and offer 1-click retry.
- [ ] **Button copy:** Zero generic *"Submit"* / *"Confirm"* / *"OK"* labels; buttons state exact outcomes/counts.
- [ ] **Inline feedback:** Direct action feedback updates the clicked control and announces it, instead of only firing a distant toast.
- [ ] **Reversible vs high-stakes actions:** Reversible actions execute immediately with inline *"Undo"* and focus restoration; irreversible/financial actions keep explicit confirmation with focus trap and return.
- [ ] **Optimistic UI:** Low-risk toggles update immediately with announced rollback on error; financial/admin mutations wait for confirmed 2xx responses.
- [ ] **Spinner delay:** Passive fetch spinners wait ~200ms; submit buttons lock at `0ms` with an in-flight guard and idempotency.
- [ ] **Async stability:** Async and temporary UI reserve layout space with responsive dimension-matched skeletons/containers so buttons never jump when content appears or disappears.
- [ ] **Hit targets:** All icon buttons have at least `44x44px` (web) or `48dp` (mobile) touch targets, and expandable rows/dropdowns make the full header clickable rather than only a corner arrow.
- [ ] **Empty states:** First-run, filtered, error, and permission views each explain the state and offer the matching next step; no bare *"No data"* screens.
- [ ] **Decline copy:** Decline, dismiss, and opt-out actions use plain, neutral wording and stay visually discoverable; zero confirmshaming copy.
- [ ] **Consent wording:** Checkboxes and toggles use plain affirmative labels understandable in one read; zero double negatives or inverted trick questions.
- [ ] **Opt-in defaults:** Non-essential consents, marketing, data sharing, and paid add-ons default to unchecked/off for new choices; saved preferences reflect prior user selections.
- [ ] **Exits & pricing:** Cancel/unsubscribe/delete flows are as direct as sign-up, full costs appear before checkout, and dismissed prompts stay dismissed.
- [ ] **Input ergonomics:** Fields trim/tolerate spaces and hyphens, allow pasting (including OTP/passwords), and set semantic `type`, `autocomplete`, and `inputmode`.
- [ ] **Visible labels:** Every input has a persistent linked `<label>` above it with inline format hints; no placeholder-only or hover-tooltip-only instructions.
- [ ] **Overlay & pointer craft:** Non-blocking overlays close via `Escape`/outside click, return focus to the trigger, and decorative layers set `pointer-events: none`.
- [ ] **Jitter-free states:** Hover, focus, active, and selected states never shift sibling layout (no `font-weight` or border-width jumps) and show `:focus-visible`.
- [ ] **Mobile specifics (when applicable):** Verified against [references/mobile.md](references/mobile.md) (safe areas, dynamic viewport, keyboard avoidance, touch hover isolation, gesture clearance, offline recovery).

## Attribution

Core Do/Don't interaction and anti-dark-pattern rules collected from Eleni Chasioti ([@EChasioti on X](https://x.com/EChasioti), [GitHub](https://github.com/elenichas)); expanded consent, form ergonomics, focus, and mobile standards informed by [Deceptive Design](https://www.deceptive.design/types), [GOV.UK Design System](https://design-system.service.gov.uk/patterns/), [Adam Silver](https://adamsilver.io), [Baymard Institute](https://baymard.com/blog), [Rauno Freiberg](https://interfaces.rauno.me), and [W3C ARIA APG](https://www.w3.org/WAI/ARIA/apg/patterns/).
