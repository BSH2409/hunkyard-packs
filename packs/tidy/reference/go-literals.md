---
surface: formatting
tier: edit
languages: go
---

- [expand-nested-composite-literals] When a Go composite literal contains several composite elements, start each outer element on its own line.
- [align-go-literal-values] In multiline Go map and keyed struct literals, give each entry its own line so gofmt can align values locally.
- [keep-go-trailing-commas] When the closing delimiter of a Go composite literal is on its own line, end the last entry with a comma.
- [order-go-table-fields] In a new Go test table, order its case fields from label to inputs to expected results.
  prefer: struct{ name string; input int; want int }
  avoid: struct{ want int; input int; name string }
- [stack-go-test-table-fields] In Go test rows with uneven field widths, put each named field on its own line instead of padding compact rows.
- [compact-go-scalar-rows] In a Go matrix literal with short scalar rows, put each row on one line at the same indentation without padding individual values.
- [omit-go-repeated-element-types] When a nested Go composite literal repeats the element type implied by its enclosing literal, omit that type from the nested literal.
  prefer: []point{{x: 1}, {x: 2}}
  avoid: []point{point{x: 1}, point{x: 2}}
