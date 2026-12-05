---
surface: testing
tier: edit
languages: all
---

- [isolate-mutable-fixtures] Give each test its own mutable fixture state so it can run independently of test order.
- [control-clock] When an assertion depends on the current time, give the code under test a fixed time through its clock or the test framework.
- [wait-for-condition] When a test waits for asynchronous work, use a completion signal or a bounded condition wait instead of a fixed sleep.
- [restore-test-global-state] When a test changes process-wide state, register restoration in teardown so it runs after an assertion failure.
- [no-parallel-global-mutation] When a test mutates shared process state, exclude it from parallel execution with tests that can observe the mutation.
- [replay-random-input] When test inputs are generated randomly, expose the failing input or seed in the failure output.
- [fixture-matches-contract] When a test case expects valid input, build fixture values that meet the production input contract.
