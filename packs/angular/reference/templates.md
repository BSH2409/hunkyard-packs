---
surface: frontend
tier: edit
languages: all
paths: *.component.html, **/*.component.html
---

- [track-for-by-identity] Give each `@for` block a `track` expression keyed by item identity.
  prefer: @for (item of items(); track item.id)
  avoid: @for (item of items(); track $index) for a list that can reorder
- [move-template-logic-out] Move template logic beyond simple conditionals into component members or pipes.
