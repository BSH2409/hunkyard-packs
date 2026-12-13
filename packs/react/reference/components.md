---
surface: frontend
tier: edit
languages: typescript, javascript
paths: *.tsx, **/*.tsx, *.jsx, **/*.jsx
---

- [derive-instead-of-storing] Compute values derivable from props or state during render instead of copying them into state.
  prefer: const fullName = `${first} ${last}`
  avoid: useEffect(() => setFullName(`${first} ${last}`), [first, last])
- [key-lists-by-identity] When a rendered list can reorder, insert, or delete items, key each item by a stable identifier from its data.
  prefer: <InvoiceRow key={invoice.id} invoice={invoice} />
  avoid: <InvoiceRow key={index} invoice={invoice} />
- [reset-state-with-key] When a component's state needs to reset for a different entity, key the component by that entity instead of resetting state in an effect.
  prefer: <ProfileForm key={userId} userId={userId} />
  avoid: useEffect(() => setDraft(emptyDraft), [userId])
- [default-to-server-components] In a React Server Components app, add `"use client"` only to files that use state, effects, refs, browser APIs, or event handlers.
- [guard-server-only-modules] Mark modules that hold database clients or secrets with `import "server-only"` so a client import fails the build.
- [prefix-boolean-props] Name boolean props with an `is`, `has`, or `can` prefix.
  prefer: <SaveButton isSaving={isSaving} />
  avoid: <SaveButton saving={isSaving} />
- [pair-handler-names] Name an event callback prop `onEvent` and the component's own handler for it `handleEvent`.
  prefer: <InvoiceList onSelect={handleSelect} />
  avoid: <InvoiceList selectCallback={doSelect} />
- [scope-context-to-slow-state] Share infrequently changing app-wide state such as theme, locale, or session through context, and keep frequently updated shared state in an external store.
- [place-suspense-near-data] Place Suspense boundaries around the components that wait for data instead of only at the route root.
