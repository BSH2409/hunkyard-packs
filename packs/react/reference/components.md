---
surface: frontend
tier: edit
languages: typescript, javascript
paths: *.tsx, **/*.tsx, *.jsx, **/*.jsx
---

- [pair-handler-names] Name an event callback prop `onEvent` and the component's own handler for it `handleEvent`.
  prefer: <InvoiceList onSelect={handleSelect} />
  avoid: <InvoiceList selectCallback={doSelect} />
- [derive-instead-of-storing] Compute values derivable from props or state during render instead of copying them into state.
  prefer: const fullName = `${first} ${last}`
  avoid: useEffect(() => setFullName(`${first} ${last}`), [first, last])
- [reset-state-with-key] Reset a component's state for another entity by changing its `key` instead of clearing the state in an effect.
  prefer: <ProfileForm key={userId} userId={userId} />
  avoid: useEffect(() => setDraft(emptyDraft), [userId])
- [default-to-server-components] Add `"use client"` only to files that use state, effects, refs, browser APIs, event handlers or a client-only library in a React Server Components app.
- [guard-server-only-modules] Mark modules that hold database clients or secrets with `import "server-only"` in a React Server Components app, so that a client import fails the build.
- [prefix-boolean-props] Name boolean props with an `is`, `has` or `can` prefix, except those that mirror a native attribute such as `disabled`.
  prefer: <SaveButton isSaving={isSaving} />
  avoid: <SaveButton saving={isSaving} />
- [scope-context-to-slow-state] Share infrequently changing app-wide state such as theme, locale, or session through context, and keep frequently updated shared state in an external store.
- [place-suspense-near-data] Place Suspense boundaries around the components that wait for data instead of only at the route root.
- [key-lists-by-identity] Key each item of a rendered list that can reorder, insert, or delete items by a stable identifier from its data.
  prefer: <InvoiceRow key={invoice.id} invoice={invoice} />
  avoid: <InvoiceRow key={index} invoice={invoice} />
