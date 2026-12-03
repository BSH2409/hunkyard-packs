# Ruby testing

- [describe-behaviour] Name RSpec examples for behaviour in plain sentences, with describe for the method and context for the condition.
- [one-expectation-focus] Keep each example focused on one behaviour; use aggregate_failures when several expectations describe that one behaviour.
- [explicit-setup] Build the data an example needs inside it or in a nearby let; avoid distant shared fixtures and deeply nested before hooks.
- [verified-doubles] Use instance_double and class_double instead of plain doubles so stubs fail when the real interface changes.
- [no-any-instance] Do not use allow_any_instance_of; inject the collaborator and stub that instance.
- [freeze-time] Control time with the test framework's time helpers instead of sleeping or comparing against Time.now.
