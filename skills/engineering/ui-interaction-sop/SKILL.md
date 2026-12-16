---
name: ui-interaction-sop
description: "Living Do/Don't UI craft and interaction SOP for interactive forms, buttons, validation, async loading states, hit targets, and empty states. Use whenever building, reviewing, or refining interactive UI components, forms, or async user flows, or when the user adds a new UI interaction tip to extend this rulebook."
---

# UI Craft & Interaction SOP

Follow these rules whenever building or modifying interactive UI components, forms, and async flows.

## Living Rulebook Protocol

This skill is a living collection of practical UI interaction rules. Whenever the user shares a new UI Do/Don't tip or lesson learned, append it as the next numbered rule in the matching section (or create a new section if needed) and add a matching check to the Pre-Completion QA Checklist.

## 1. Forms & Validation

### Rule 1: Validate on blur, then live on change
- **Do:** Wait until a field loses focus (`onBlur`) before showing its first validation error. Once a field is in an error state, switch to live validation (`onChange`) so the error clears the moment the input becomes valid.
- **Don't:** Show validation errors while the user is still typing their first attempt.

### Rule 2: Explain disabled submit/action buttons
- **Do:** Whenever a button is disabled due to missing or invalid input, render a 1-line helper message directly adjacent to the button stating the exact requirement (e.g., *"Enter a password to continue"*). Update or clear it once the requirement is met.
- **Don't:** Leave a button greyed out with no visible explanation of why it cannot be clicked.

### Rule 3: Preserve input on failed requests
- **Do:** On submission failure, keep every form field's current value intact, explicitly reassure the user their input is preserved (e.g., *"Couldn't send. Your message is saved."*), and turn the submit button into a 1-click retry (*"Try again"*).
- **Don't:** Clear or reset form fields after a network or server error.

## 2. Buttons, Actions & Feedback

### Rule 4: Use outcome-specific button labels
- **Do:** Name the exact action and object — including counts when relevant (e.g., *"Send 3 invites"*, *"Delete 12 files"*, *"Publish post"*). Use destructive styling for irreversible deletions.
- **Don't:** Use generic labels like *"Submit"*, *"Confirm"*, or *"OK"* that force the user to re-read the dialog.

### Rule 5: Show feedback where the click happened
- **Do:** For direct button actions (e.g., copy link, save), reflect the result inline on the clicked button itself (e.g., *"Copy link"* → *"✓ Copied!"*, then revert after a short delay).
- **Don't:** Rely solely on a distant corner toast far from the user's focal point.

### Rule 6: Prefer inline Undo over confirmation modals for reversible actions
- **Do:** For reversible actions (e.g., archive, dismiss, remove from list), execute immediately on click and replace or annotate the affected item in place with a 1-click *"Undo"* action.
- **Don't:** Interrupt reversible actions with *"Are you sure?"* confirmation modals. Keep confirmation dialogs strictly for irreversible or high-stakes actions (payments, order cancellation/rejection, account deletion, admin overrides).

## 3. Async States, Loading & Stability

### Rule 7: Use optimistic updates only for low-stakes, high-success actions
- **Do:** For low-risk, high-success mutations (e.g., likes, toggles, bookmarks, UI filters), update the UI immediately on click. If the request fails, visibly roll back to the previous state and show a concise inline error (e.g., *"Couldn't like. Undone."*).
- **Don't:** Block low-risk toggles behind a spinner — and **never** show optimistic success for financial, billing, order state-machine, or privileged admin mutations before a confirmed 2xx server response.

### Rule 8: Delay passive spinners by ~200ms (still lock submits at 0ms)
- **Do:** Wait ~200ms before rendering a loading spinner on page/list fetches so fast requests (<200ms) transition straight to content without flicker. Still disable submit buttons immediately at `0ms` to prevent duplicate requests on slow networks.
- **Don't:** Flash a spinner at `0ms` for fast reads, or leave submit buttons clickable while an async mutation is in flight.

### Rule 9: Prevent layout shift with dimension-matched skeletons
- **Do:** Reserve exact vertical/horizontal space up front using skeletons or fixed containers for async banners, cards, or list items so existing interactive controls never shift when late content arrives.
- **Don't:** Inject async content above buttons or clickable elements without reserved space.

## 4. Targets & Empty States

### Rule 10: Enforce minimum 44x44px (web) / 48dp (mobile) hit areas
- **Do:** Keep icon visuals compact, but expand the interactive hit target (via padding or pseudo-elements) to at least `44x44px` (`min-w-11 min-h-11` on web) or `48dp` on mobile.
- **Don't:** Bind click/tap targets strictly to small icon bounds (e.g., 16-28px).

### Rule 11: Design empty states to guide the next step
- **Do:** Every empty view must include: (1) a visual/icon cue, (2) a clear title stating what is empty (*"No projects yet"*), (3) a 1-line explanation of what belongs there, and (4) a primary CTA that creates or adds the first item in one click.
- **Don't:** Render bare *"No data"* or blank containers.

---

## Pre-Completion QA Checklist

Before marking any UI task complete, verify:
- [ ] **Validation:** Errors trigger on `blur`, then clear live on `change` once flagged.
- [ ] **Disabled states:** Every disabled button has adjacent helper text stating what is missing.
- [ ] **Error recovery:** Failed form submissions retain all user input and offer 1-click retry.
- [ ] **Button copy:** Zero generic *"Submit"* / *"Confirm"* / *"OK"* labels; buttons state exact outcomes/counts.
- [ ] **Inline feedback:** Direct action feedback updates the clicked control instead of only firing a distant toast.
- [ ] **Reversible vs high-stakes actions:** Reversible actions execute immediately with inline *"Undo"*; irreversible/financial actions keep explicit confirmation.
- [ ] **Optimistic UI:** Low-risk toggles update immediately with rollback on error; financial/admin mutations wait for confirmed 2xx responses.
- [ ] **Spinner delay:** Passive fetch spinners wait ~200ms; submit buttons lock at `0ms` against double-submit.
- [ ] **Zero CLS:** Async content reserves layout space with matching skeletons so buttons never jump.
- [ ] **Hit targets:** All icon buttons have at least `44x44px` (web) or `48dp` (mobile) touch targets.
- [ ] **Empty states:** No bare *"No data"* screens; every empty state explains what goes there + includes a primary CTA.

## Attribution

Core Do/Don't interaction rules collected from Eleni Chasioti ([@EChasioti on X](https://x.com/EChasioti), [GitHub](https://github.com/elenichas)).
