---
surface: testing
tier: edit
languages: all
---

- [use-real-collaborators] Use real in-process collaborators in behavior tests, reserving test doubles for external services or nondeterministic inputs.
- [block-unexpected-live-network] When a test suite uses doubles for external HTTP, configure the test harness to reject unexpected live requests.
- [scope-fixture-setup] Place fixture setup in the smallest test scope that contains every case using it.
- [exercise-boundary-failures] When testing recovery from a dependency failure, make the boundary double return the failure shape emitted by that dependency.
- [ground-double-behavior] Base a test double's responses and errors on a recorded response, the dependency's documented contract, or a contract test.
