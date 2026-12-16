---
surface: testing
tier: edit
languages: all
---

- [use-real-collaborators] Use real in-process collaborators in behavior tests, reserving test doubles for external services or nondeterministic inputs.
- [block-unexpected-live-network] Configure the test harness to reject unexpected live requests when a test suite uses doubles for external HTTP.
- [scope-fixture-setup] Place fixture setup in the smallest test scope that contains every case using it.
- [exercise-boundary-failures] Make the boundary double return the failure shape emitted by that dependency when testing recovery from a dependency failure.
- [ground-double-behavior] Base a test double's responses and errors on a recorded response, the dependency's documented contract, or a contract test.
