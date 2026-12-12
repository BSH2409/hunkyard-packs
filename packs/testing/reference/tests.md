---
surface: testing
tier: edit
languages: all
---

- [cover-changed-behavior] When changing behavior, add or update an automated test for it in the same diff.
- [prove-regression-test] When adding a regression test, confirm it fails for the reported behavior by running it against the unfixed code.
- [cover-contract-edges] When testing a changed contract, cover empty inputs, supported limits, and failure paths that the contract defines.
- [cover-existing-records] When a change still reads an older persisted format, exercise the changed reader with a fixture written in that format.
- [test-duplicate-delivery] When repeat delivery can duplicate a nonrepeatable effect, deliver the same operation twice in a test and assert that the destination observed one effect.
- [test-cross-component-contract] When changing an integration’s serialization or transport contract, exercise it through the real transport against a test endpoint.
- [record-missing-test-seam] When no test seam reproduces the call pattern that triggered a bug, record the missing seam instead of adding a regression test at a shallower seam.
- [name-test-by-behavior] Name each test for the behavior and condition it checks.
  prefer: test("returns no markets when none match the query")
  avoid: test("search works 2")
