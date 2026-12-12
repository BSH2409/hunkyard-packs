---
surface: frontend
tier: edit
languages: typescript, javascript
paths: *.vue, **/*.vue, **/composables/*.ts, **/composables/**/*.ts, **/stores/*.ts, **/stores/**/*.ts
---

- [call-composables-in-setup] Call composables that use lifecycle hooks or `inject` synchronously in `setup`, before any `await` or condition.
- [accept-maybe-ref-inputs] Accept `MaybeRefOrGetter` inputs in composables and read them with `toValue`.
  prefer: function useAuction(id: MaybeRefOrGetter<string>)
  avoid: function useAuction(id: string)
- [type-injection-keys] Type `provide` and `inject` keys as `InjectionKey<T>` symbols.
- [provide-readonly-state] Provide a `readonly` ref with an explicit updater function instead of a mutable ref.
- [pass-refs-to-query-keys] Put the ref or computed itself in a vue-query key instead of its `.value`.
  prefer: queryKey: ['auction', auctionId]
  avoid: queryKey: ['auction', auctionId.value]
