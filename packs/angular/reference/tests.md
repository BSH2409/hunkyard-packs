---
surface: testing
tier: edit
languages: typescript
paths: *.spec.ts, **/*.spec.ts
---

- [verify-http-expectations] When a test uses `HttpTestingController`, call `verify()` after each test so unexpected requests fail it.
  prefer: afterEach(() => httpMock.verify());
  avoid: a spec that flushes expected requests without verifying
- [drive-components-with-harnesses] Interact with Angular Material and CDK components through their component harnesses instead of DOM selectors.
