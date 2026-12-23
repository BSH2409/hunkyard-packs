---
surface: testing
tier: edit
languages: all
---

- [exercise-boundary-failures] Make a dependency's double fail the way the real one does when testing recovery.
- [ground-double-behavior] Base a test double's responses and errors on a recorded response, the dependency's documented contract, or a contract test.
- [use-real-collaborators] Use real in-process collaborators in new behavior tests, reserving test doubles for external services and nondeterministic inputs.
- [block-unexpected-live-network] Configure the test harness to reject unexpected live requests when a test suite uses doubles for external HTTP.
- [scope-fixture-setup] Place fixture setup in the smallest test scope that contains every case using it.
