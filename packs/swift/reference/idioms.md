---
surface: architecture
tier: edit
languages: swift
---

- [unwrap-optionals-safely] Unwrap an optional with `guard let`, `if let` or `??` instead of `!`, unless its value is a constant that cannot be nil.
  prefer: guard let url = URL(string: raw) else { throw LinkError.invalid(raw) }
  avoid: let url = URL(string: raw)!
- [default-to-structs] Model data as a `struct` and use a `class` only when the type needs identity or shared reference semantics.
- [model-states-with-associated-values] Model mutually exclusive states as an `enum` whose cases carry their own associated values.
  prefer: enum LoadState { case loading; case loaded([Item]); case failed(Error) }
  avoid: var isLoading: Bool; var items: [Item]?; var error: Error?
