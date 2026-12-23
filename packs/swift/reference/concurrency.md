---
surface: architecture
tier: edit
languages: swift
---

- [isolate-shared-state-in-actors] Protect shared mutable state with an `actor`, or with `Mutex` where callers are synchronous, instead of an unsynchronized class.
- [send-only-sendable-values] Pass only `Sendable` values across concurrency isolation boundaries.
- [prefer-structured-tasks] Run child work inside an async function with `async let` or a task group instead of `Task {}`, so that it is cancelled with its parent.
  prefer: async let profile = loadProfile(id); async let orders = loadOrders(id)
  avoid: Task { profile = await loadProfile(id) }; Task { orders = await loadOrders(id) }
- [update-ui-on-main-actor] Mark types that own UI state `@MainActor`.
