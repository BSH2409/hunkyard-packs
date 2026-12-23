---
surface: frontend
tier: edit
languages: all
paths: *.component.html, **/*.component.html
---

- [track-for-by-identity] Track the items of a `@for` block by their identity when the list can change, instead of by `$index`.
  prefer: @for (item of items(); track item.id)
  avoid: @for (item of items(); track $index)
- [move-template-logic-out] Move a template expression that combines several conditions or transforms data into a `computed` member or a pipe.
