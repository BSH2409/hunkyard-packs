---
surface: testing
tier: edit
languages: all
---

- [snapshot-contract-fields] Limit a snapshot to the fields the test is about, leaving out incidental data such as timestamps.
- [report-input-on-failure] Include the case label or input in the failure output when one assertion runs for several inputs.
- [assert-observable-behavior] Assert observable results through the entry point that callers use.
- [independent-expectations] Use expected values from the contract or a worked example instead of computing them with the code under test.
  prefer: expect(discount(100, 20)).toBe(80)
  avoid: expect(discount(100, 20)).toBe(discount(100, 20))
- [assert-specific-failure] Assert the error type or code in a test of an expected failure, around only the call that should fail.
  prefer: expect(() => parse(input)).toThrow(InvalidFormat)
  avoid: expect(() => parse(input)).toThrow()
- [assert-dynamic-field-contract] Match a value the test cannot control, such as a random ID, by its type or format instead of a hard-coded value.
  prefer: expect(result.id).toMatch(idPattern)
  avoid: expect(result.id).toBe("3f2a9c")
