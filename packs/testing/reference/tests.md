---
surface: testing
tier: edit
languages: all
---

- [cover-changed-behavior] Add or update an automated test for changed behavior in the same diff.
- [prove-regression-test] Confirm a new regression test fails for the reported behavior by running it against the unfixed code.
- [cover-contract-edges] Cover empty inputs, supported limits, and failure paths that the contract defines when testing a changed contract.
- [cover-existing-records] Exercise the changed reader with a fixture written in that format when a change still reads an older persisted format.
- [test-duplicate-delivery] Deliver the same operation twice in a test and assert that the destination observed one effect when repeat delivery can duplicate a nonrepeatable effect.
- [test-cross-component-contract] Exercise a changed integration serialization or transport contract through the real transport against a test endpoint.
- [record-missing-test-seam] Record the missing seam instead of adding a regression test at a shallower seam when no test seam reproduces the call pattern that triggered a bug.
- [name-test-by-behavior] Name each test for the behavior and condition it checks.
  prefer: test("returns no markets when none match the query")
  avoid: test("search works 2")
