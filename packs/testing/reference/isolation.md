---
surface: testing
tier: edit
languages: all
---

- [isolate-mutable-fixtures] Give each test its own mutable fixture state so it can run independently of test order.
- [control-clock] Give the code under test a fixed time through its clock or the test framework when an assertion depends on the current time.
- [wait-for-condition] Use a completion signal or a bounded condition wait instead of a fixed sleep when a test waits for asynchronous work.
- [restore-test-global-state] Register restoration in teardown, so it runs after an assertion failure, when a test changes process-wide state.
- [no-parallel-global-mutation] Exclude a test that mutates shared process state from parallel execution with tests that can observe the mutation.
- [replay-random-input] Expose the failing input or seed in the failure output when test inputs are generated randomly.
- [fixture-matches-contract] Build fixture values that meet the production input contract when a test case expects valid input.
