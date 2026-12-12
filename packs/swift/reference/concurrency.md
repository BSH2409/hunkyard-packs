---
surface: architecture
tier: edit
languages: swift
---

- [isolate-shared-state-in-actors] Protect shared mutable state with an `actor` instead of manual locks or an unsynchronized class.
- [send-only-sendable-values] Pass only `Sendable` values across concurrency isolation boundaries.
- [prefer-structured-tasks] Run concurrent child work with `async let` or a task group instead of unstructured `Task {}` so it is cancelled with its parent.
  prefer: async let profile = loadProfile(id); async let orders = loadOrders(id)
  avoid: Task { profile = await loadProfile(id) }
- [update-ui-on-main-actor] Mark types that own UI state `@MainActor`.
