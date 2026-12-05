---
surface: testing
tier: edit
languages: all
---

- [assert-observable-behavior] Assert observable results through the entry point that callers use.
- [independent-expectations] Use expected values from the contract or a worked example instead of computing them with the code under test.
  prefer: expect(discount(100, 20)).toBe(80)
  avoid: expect(discount(100, 20)).toBe(discount(100, 20))
- [assert-specific-failure] When a test expects a particular failure, assert its public error code or type around the action under test.
  prefer: expect(() => parse(input)).toThrow(InvalidFormat)
  avoid: expect(() => parse(input)).toThrow()
- [assert-dynamic-field-contract] When an output value is generated and unpredictable, assert its promised type or format instead of matching a fixed value.
  prefer: expect(result.id).toMatch(idPattern)
  avoid: expect(result.id).toBe(savedId)
- [snapshot-contract-fields] When snapshotting an output with incidental data, limit the snapshot to the fields whose values are part of the tested contract.
- [report-input-on-failure] When one assertion runs for several inputs, include the case label or input in the failure output.
