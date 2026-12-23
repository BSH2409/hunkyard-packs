---
surface: frontend
tier: edit
languages: all
paths: *.tsx, **/*.tsx, *.jsx, **/*.jsx, *.vue, **/*.vue, *.svelte, **/*.svelte
---

- [keep-view-state-in-url] Keep a page's shareable state, such as filters, sort order, page number and search query, in the URL.
  prefer: /invoices?status=overdue&page=2
  avoid: filters held only in component state
- [cache-server-state-separately] Read server data from the project's query cache or loader, when it has one, instead of copying it into a client store.
- [roll-back-failed-optimistic-updates] Keep the previous state when applying an optimistic update, restore it if the request fails, and show the failure to the user.
- [load-view-data-in-parallel] Fetch a view's independent data in parallel instead of in a parent-then-child request chain.
