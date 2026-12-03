# Testing

- [test-with-change] Ship every behaviour change with a test that fails without the change.
- [reproduce-first] Before fixing a bug, write a test or script that reproduces it, and keep the test.
- [test-behaviour] Assert on observable behaviour through the public interface, not on private methods or the order of internal calls.
- [one-reason-to-fail] Give each test one behaviour and a name that states it, so a failure says what broke.
- [real-over-mock] Use the real collaborator when it is fast and deterministic; mock only at process, network and clock boundaries.
- [edge-cases] Cover the empty, boundary and failure cases of new logic, not only the expected path.
- [deterministic-tests] Remove time, randomness, ordering and network from tests by injecting them; never fix a flaky test with a sleep or a retry.
- [run-before-done] Run the affected tests and read the output before saying a change works.
