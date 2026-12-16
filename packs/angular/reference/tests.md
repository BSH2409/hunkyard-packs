---
surface: testing
tier: prompt
---

- [verify-http-expectations] Call `verify()` after each test that uses `HttpTestingController` so unexpected requests fail it.
  prefer: afterEach(() => httpMock.verify());
  avoid: a spec that flushes expected requests without verifying
- [drive-components-with-harnesses] Interact with Angular Material and CDK components through their component harnesses instead of DOM selectors.
