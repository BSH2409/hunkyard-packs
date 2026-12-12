---
surface: architecture
tier: edit
languages: swift
---

- [default-to-structs] Model data as a `struct` and use a `class` only when the type needs identity or shared reference semantics.
- [model-states-with-associated-values] Model mutually exclusive states as an `enum` whose cases carry their own associated values.
  prefer: enum LoadState { case loading; case loaded([Item]); case failed(Error) }
  avoid: var isLoading: Bool; var items: [Item]?; var error: Error?
- [unwrap-optionals-safely] Unwrap optionals with `guard let`, `if let`, or `??` instead of force-unwrapping them.
  prefer: guard let url = URL(string: raw) else { throw LinkError.invalid(raw) }
  avoid: let url = URL(string: raw)!
