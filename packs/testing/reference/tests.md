---
surface: testing
tier: edit
languages: all
---

- [cover-changed-behavior] Add or update an automated test for changed behavior in the same diff when the project has tests.
- [prove-regression-test] Confirm that a new regression test fails without the fix, for the reported reason, or report that you have not run it that way.
- [test-duplicate-delivery] Deliver the same message twice in a test of a handler whose effect should happen once, and assert one effect.
- [cover-contract-edges] Cover empty inputs, supported limits, and failure paths that the contract defines when testing a changed contract.
- [cover-existing-records] Test a reader that still supports an older stored format with a fixture in the older format.
- [test-cross-component-contract] Test a changed serialization or transport contract through the real transport when the project has a test endpoint for it.
- [record-missing-test-seam] Report why a bug has no regression test when no test can reproduce it, instead of adding one that would pass without the fix.
- [name-test-by-behavior] Name each test for the behavior and condition it checks.
  prefer: test("returns no markets when none match the query")
  avoid: test("search works 2")
