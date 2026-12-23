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
- [align-go-literal-values] Give each entry of a multiline Go map or keyed struct literal its own line so gofmt can align values locally.
- [keep-go-trailing-commas] End the last entry with a comma when the closing delimiter of a Go composite literal is on its own line.
- [omit-go-repeated-element-types] Omit the element type from a nested Go composite literal when its enclosing literal already implies it.
  prefer: []point{{x: 1}, {x: 2}}
  avoid: []point{point{x: 1}, point{x: 2}}
