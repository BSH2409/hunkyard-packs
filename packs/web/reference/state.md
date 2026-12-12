---
surface: frontend
tier: edit
languages: all
paths: *.tsx, **/*.tsx, *.jsx, **/*.jsx, *.vue, **/*.vue, *.svelte, **/*.svelte, *.ts, **/*.ts, *.js, **/*.js
---

- [keep-view-state-in-url] Keep shareable view state such as filters, sort order, page, active tab, and search query in the URL.
  prefer: /invoices?status=overdue&page=2
  avoid: filters held only in component state
- [cache-server-state-separately] Hold data fetched from the server in a server-state cache instead of copying it into a client store.
- [roll-back-failed-optimistic-updates] When applying an optimistic update, keep the previous state, restore it if the request fails, and show the failure to the user.
- [load-view-data-in-parallel] Fetch a view's independent data in parallel instead of in a parent-then-child request chain.
