---
surface: frontend
tier: prompt
languages: all
---

- [match-name-to-visible-label] Include a control's visible text in its accessible name.
- [associate-form-errors] Associate the error text with the invalid control when validation rejects a field.
- [announce-status-updates] Make the meaningful update available to assistive technology when a workflow changes status without moving focus.
- [pair-color-with-meaning] Add text or another perceivable cue that conveys the same meaning when color conveys a state or error.
- [check-assistive-technology] Verify the affected sequence with supported assistive technology when a change affects announcements or reading order.
- [verify-zoom-and-reflow] Verify that essential content and controls stay usable at the project's supported zoom and narrow viewport sizes after changing a web layout.
- [honor-reduced-motion] Disable or reduce non-essential motion when the user prefers reduced motion.
  prefer: @media (prefers-reduced-motion: reduce) { .hero { animation: none; } }
  avoid: an entrance animation with no reduced-motion variant
- [use-landmark-elements] Structure pages with `header`, `nav`, `main`, and `footer` landmarks instead of generic `div` wrappers.
