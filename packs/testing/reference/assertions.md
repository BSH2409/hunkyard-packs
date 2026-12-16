---
surface: testing
tier: edit
languages: all
---

- [assert-observable-behavior] Assert observable results through the entry point that callers use.
- [independent-expectations] Use expected values from the contract or a worked example instead of computing them with the code under test.
  prefer: expect(discount(100, 20)).toBe(80)
  avoid: expect(discount(100, 20)).toBe(discount(100, 20))
- [assert-specific-failure] Assert the public error code or type of a failure a test expects around the action under test.
  prefer: expect(() => parse(input)).toThrow(InvalidFormat)
  avoid: expect(() => parse(input)).toThrow()
- [assert-dynamic-field-contract] Assert a generated, unpredictable output value's promised type or format instead of matching a fixed value.
  prefer: expect(result.id).toMatch(idPattern)
  avoid: expect(result.id).toBe(savedId)
- [snapshot-contract-fields] Limit the snapshot to the fields whose values are part of the tested contract when snapshotting an output with incidental data.
- [report-input-on-failure] Include the case label or input in the failure output when one assertion runs for several inputs.
