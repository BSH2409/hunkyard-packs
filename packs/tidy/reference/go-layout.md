---
surface: formatting
tier: edit
languages: go
---

- [break-compound-arguments] Lay out a Go call's arguments one per line when it passes several compound expressions.
- [align-go-grouped-values] Use gofmt's alignment for initializer columns in a parenthesized Go declaration group.
- [align-go-struct-fields] Put each field of a Go struct declaration on its own line so gofmt can align the names, types and tags.
- [align-go-trailing-comments] Keep adjacent Go lines with trailing comments together and let gofmt align their comment markers.
- [align-go-local-assignments] Put one space on either side of a short declaration's `:=` in Go code formatted with gofmt.
  prefer: limit := 5
  avoid: limit   := 5
- [space-switch-bodies] Put one blank line before each case after the first in a Go switch with multi-statement cases.
- [attach-go-control-braces] Keep the opening brace on the final line of the header in Go control statements with braced bodies.
- [keep-go-else-attached] Put `else` on the same line as the preceding closing brace in a Go if statement with an else branch.
- [trail-go-binary-operators] Leave the operator at the end of the preceding line when breaking a Go binary expression across lines.
- [group-go-multiline-results] Put each result on its own line when a Go signature wraps its result list.
