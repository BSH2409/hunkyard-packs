---
surface: formatting
tier: edit
languages: go
---

- [expand-nested-composite-literals] Start each outer element on its own line when a Go composite literal contains several composite elements.
- [align-go-literal-values] Give each entry of a multiline Go map or keyed struct literal its own line so gofmt can align values locally.
- [keep-go-trailing-commas] End the last entry with a comma when the closing delimiter of a Go composite literal is on its own line.
- [order-go-table-fields] Order a new Go test table's case fields from label to inputs to expected results.
  prefer: struct{ name string; input int; want int }
  avoid: struct{ want int; input int; name string }
- [stack-go-test-table-fields] Put each named field of a Go test row with uneven field widths on its own line instead of padding compact rows.
- [compact-go-scalar-rows] Put each row of a Go matrix literal with short scalar rows on one line at the same indentation, without padding individual values.
- [omit-go-repeated-element-types] Omit the element type from a nested Go composite literal when its enclosing literal already implies it.
  prefer: []point{{x: 1}, {x: 2}}
  avoid: []point{point{x: 1}, point{x: 2}}
