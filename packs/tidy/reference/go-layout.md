---
surface: formatting
tier: edit
languages: go
---

- [break-compound-arguments] When a Go call passes several compound expressions, lay out its arguments one per line.
- [align-go-grouped-values] In a parenthesized Go declaration group, use gofmt's alignment for initializer columns.
- [align-go-struct-fields] In Go struct declarations, put each field on its own line so gofmt can align the names, types and tags.
- [align-go-trailing-comments] When adjacent Go lines carry trailing comments, keep the lines together and use gofmt to align their comment markers.
- [align-go-local-assignments] In Go code formatted with gofmt, put one space on either side of a short declaration's `:=`.
  prefer: limit := 5
  avoid: limit   := 5
- [space-switch-bodies] In a Go switch with multi-statement cases, put one blank line before each case after the first.
- [attach-go-control-braces] In Go control statements with braced bodies, keep the opening brace on the final line of the header.
- [keep-go-else-attached] In a Go if statement with an else branch, put `else` on the same line as the preceding closing brace.
- [trail-go-binary-operators] When breaking a Go binary expression across lines, leave the operator at the end of the preceding line.
- [group-go-multiline-results] When a Go signature wraps its result list, put each result on its own line.
