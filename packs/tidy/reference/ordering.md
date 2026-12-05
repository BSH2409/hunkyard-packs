---
surface: formatting
tier: edit
languages: all
---

- [follow-call-order] Within a group of private helpers whose declarations can move independently, place callers above the helpers they call.
- [group-related-constants] Within a constant section, keep constants that define the same option set or limit adjacent.
- [order-constant-scales] When independent constants describe successive sizes or thresholds on one scale, declare them from lowest to highest.
- [order-independent-imports] Within an import or require group, sort load-order-independent entries by source path.
- [order-record-keys] When writing independent keys in a record literal, follow the schema's field order or the established key order of sibling literals.
- [order-option-keys] When a new option literal has no schema or sibling order, place required option keys before optional ones while preserving evaluation and iteration order where observable.
- [order-sibling-parameters] When sibling functions accept the same inputs in new signatures, keep the shared parameters in the same relative order.
- [order-keyword-arguments] When keyword arguments can move without changing expression evaluation or observed key order, list them in the order of the callee's signature.
- [order-tests-by-subject] When independent tests cover several functions in one source file, order the tests by the corresponding function definitions.
- [order-test-rows-by-branch] When independent test rows exercise distinct branches of one function, order the rows by the branches' appearance in the function.
