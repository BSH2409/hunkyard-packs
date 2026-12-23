---
surface: formatting
tier: edit
languages: go
---

- [expand-nested-composite-literals] Start each element on its own line in a Go literal of structs, maps or slices that does not fit on one line.
- [order-go-table-fields] Order a new Go test table's case fields from label to inputs to expected results.
  prefer: struct{ name string; input int; want int }
  avoid: struct{ want int; input int; name string }
- [stack-go-test-table-fields] Put each field of a Go test row on its own line when the row does not fit on one line.
- [compact-go-scalar-rows] Keep each row of short numbers in a Go matrix literal on one line, without padding the values.
