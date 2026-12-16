---
surface: formatting
tier: edit
languages: all
---

- [follow-call-order] Within a group of private helpers whose declarations can move independently, place callers above the helpers they call.
- [group-related-constants] Within a constant section, keep constants that define the same option set or limit adjacent.
- [order-constant-scales] Declare independent constants that describe successive sizes or thresholds on one scale from lowest to highest.
- [order-independent-imports] Within an import or require group, sort load-order-independent entries by source path.
- [order-record-keys] Follow the schema's field order or the established key order of sibling literals when writing independent keys in a record literal.
- [order-option-keys] Place required option keys before optional ones while preserving evaluation and iteration order where observable when a new option literal has no schema or sibling order.
- [order-sibling-parameters] Keep the shared parameters in the same relative order when sibling functions accept the same inputs in new signatures.
- [order-keyword-arguments] List keyword arguments in the order of the callee's signature when they can move without changing expression evaluation or observed key order.
- [order-tests-by-subject] Order the tests by the corresponding function definitions when independent tests cover several functions in one source file.
- [order-test-rows-by-branch] Order the rows by the branches' appearance in the function when independent test rows exercise distinct branches of one function.
