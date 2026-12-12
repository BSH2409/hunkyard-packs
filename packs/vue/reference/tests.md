---
surface: testing
tier: edit
languages: typescript, javascript
paths: *.spec.ts, **/*.spec.ts, *.test.ts, **/*.test.ts
---

- [await-vue-trigger] Await `trigger` and `setValue` calls in Vue Test Utils tests.
  prefer: await wrapper.find('button').trigger('click')
  avoid: wrapper.find('button').trigger('click')
- [fresh-pinia-per-test] Give each test its own Pinia instance through `setActivePinia(createPinia())` or `createTestingPinia`.
- [host-lifecycle-composables] Test composables that use lifecycle hooks or `inject` through a host component.
