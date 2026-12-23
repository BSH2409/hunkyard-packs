---
surface: frontend
tier: prompt
languages: all
---

- [match-name-to-visible-label] Include a control's visible text in its accessible name.
- [associate-form-errors] Tie a field's validation error to its control with `aria-describedby` and `aria-invalid`.
- [announce-status-updates] Announce a status change that does not move focus through a live region such as `role="status"`.
- [pair-color-with-meaning] Pair a color that signals a state or error with text or an icon that says the same.
- [check-assistive-technology] Test a change to announcements or reading order with a screen reader, or report it as untested.
- [verify-zoom-and-reflow] Check that a changed web layout stays usable in a 320-pixel-wide viewport, or at the sizes the project supports.
- [honor-reduced-motion] Disable or reduce non-essential motion when the user prefers reduced motion.
  prefer: @media (prefers-reduced-motion: no-preference) { .hero { animation: rise 600ms; } }
  avoid: .hero { animation: rise 600ms; }
- [use-landmark-elements] Mark the regions of a new page with the `header`, `nav`, `main` and `footer` elements that fit them instead of `div` wrappers.
