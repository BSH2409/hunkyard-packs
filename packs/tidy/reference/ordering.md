---
surface: formatting
tier: edit
languages: all
---

- [order-record-keys] Write a record's keys in the order of its schema, or of its sibling literals when it has no schema.
- [order-keyword-arguments] List keyword arguments in the order of the callee's signature.
- [order-tests-by-subject] Order the tests of one source file like the functions they test.
- [order-test-rows-by-branch] Order the rows of a test table like the branches of the function they exercise.
- [follow-call-order] Place a caller above the private helpers it calls in new code, where the language lets a helper be defined below its use.
- [group-related-constants] Keep constants that belong to one option set or limit next to each other.
- [order-constant-scales] Declare constants for successive sizes or thresholds on one scale from lowest to highest.
- [order-independent-imports] Sort the imports within a group by source path when their load order does not matter.
- [order-option-keys] Put required keys before optional ones in a new options object that has no schema or sibling to follow.
- [order-sibling-parameters] Keep the parameters that sibling functions share in the same order in new signatures.
