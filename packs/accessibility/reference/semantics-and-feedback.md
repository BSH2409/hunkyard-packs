---
surface: frontend
tier: prompt
languages: all
---

- [match-name-to-visible-label] When a control has visible text, include that text in its accessible name.
- [associate-form-errors] When validation rejects a field, associate the error text with the invalid control.
- [announce-status-updates] When a workflow changes status without moving focus, make the meaningful update available to assistive technology.
- [pair-color-with-meaning] When color conveys a state or error, add text or another perceivable cue that conveys the same meaning.
- [check-assistive-technology] When a change affects announcements or reading order, verify the affected sequence with supported assistive technology.
- [verify-zoom-and-reflow] When changing a web layout, verify that essential content and controls remain usable at the project's supported zoom and narrow viewport sizes.
- [honor-reduced-motion] When adding non-essential motion, disable or reduce it when the user prefers reduced motion.
  prefer: @media (prefers-reduced-motion: reduce) { .hero { animation: none; } }
  avoid: an entrance animation with no reduced-motion variant
- [use-landmark-elements] Structure pages with `header`, `nav`, `main`, and `footer` landmarks instead of generic `div` wrappers.
