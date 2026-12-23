---
surface: testing
tier: edit
languages: all
---

- [no-parallel-global-mutation] Exclude a test that mutates shared process state from parallel execution with tests that can observe the mutation.
- [replay-random-input] Expose the failing input or seed in the failure output when test inputs are generated randomly.
- [isolate-mutable-fixtures] Give each test its own mutable fixture state so it can run independently of test order.
- [control-clock] Set the time through the code's clock or the test framework when an assertion depends on it.
- [wait-for-condition] Use a completion signal or a bounded condition wait instead of a fixed sleep when a test waits for asynchronous work.
- [restore-test-global-state] Restore in teardown any process-wide state a test changes, so that it is restored after a failed assertion too.
- [fixture-matches-contract] Build fixtures for valid input from values that production would accept.
