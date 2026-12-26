# Mobile Interaction Reference

Load this reference alongside `SKILL.md` whenever building or reviewing iOS, Android, React Native, Flutter, or mobile-web interfaces.

### Rule M1: Respect safe-area insets and dynamic viewports
- **Do:** Pad fixed headers, bottom bars, sheets, and floating CTAs using `env(safe-area-inset-*)` (mobile web) or native safe-area insets, and size full-height screens with `100dvh` / dynamic viewport units rather than `100vh`.
- **Don't:** Let bottom buttons clip under system home indicators or notches, or cause scroll jumps when mobile browser address bars expand and collapse.

### Rule M2: Keep active inputs and CTAs clear of the software keyboard
- **Do:** Scroll focused fields and primary actions above the on-screen keyboard, set matching `inputmode` and `enterkeyhint` (`next`, `done`, `search`, `send`) so the keyboard Return key advances or submits predictably, and keep mobile-web input font size at least `16px` to prevent unwanted iOS auto-zoom.
- **Don't:** Let the virtual keyboard cover the focused field or submit CTA, or force iOS Safari to zoom in on `<input>` elements styled below `16px`.

### Rule M3: Isolate hover styles and eliminate tap lag
- **Do:** Gate hover visuals behind `@media (hover: hover) and (pointer: fine)` on web, give touch targets crisp `:active`/press-down feedback, and apply `touch-action: manipulation` on interactive controls to remove double-tap zoom delay.
- **Don't:** Leave sticky hover highlights stuck after tapping on touchscreens, or hide essential actions and hints behind hover-only interactions.

### Rule M4: Avoid gesture and OS edge-swipe conflicts
- **Do:** Keep screen-edge margins clear for OS back/home swipe gestures, avoid nesting same-axis horizontal carousels inside swipeable tabs or drawers, and always provide a visible tap control alongside swipe-only row actions.
- **Don't:** Hijack system edge-back swipes or bury critical actions (archive, delete, open menu) inside undiscoverable swipe gestures with no tap alternative.

### Rule M5: Survive backgrounding and flaky mobile networks
- **Do:** Preserve in-progress form and draft state across app backgrounding and brief connectivity drops, surface offline status inline with a 1-click retry, and enforce request timeouts so requests cannot spin forever.
- **Don't:** Wipe user edits when the app resumes from background or a cellular handoff fails, or leave an indefinite loading state without recovery.

## Mobile QA Checklist

- [ ] **Safe areas & viewport:** Top/bottom fixed bars honor safe-area insets and dynamic viewport height (`100dvh`) without clipping or jumps.
- [ ] **Keyboard clearance:** Focused inputs and primary submit buttons stay visible above the software keyboard; `inputmode`/`enterkeyhint` match field types; mobile-web inputs are `>=16px`.
- [ ] **Touch states:** Hover rules are scoped to `@media (hover: hover) and (pointer: fine)`, press feedback is immediate, and `touch-action: manipulation` prevents tap delay.
- [ ] **Gesture safety:** Screen edges stay free for OS back gestures, no conflicting nested horizontal gestures, and every swipe action has a visible tap alternative.
- [ ] **Flaky-network resilience:** Drafts survive backgrounding/transient drops, and offline/timeout states show an inline 1-click retry.
