---
surface: formatting
tier: edit
languages: go
---

- [break-compound-arguments] Put each argument of a Go call on its own line when two or more are function literals, composite literals or nested calls and the call does not fit on one line.
- [align-go-struct-fields] Put fields of different types on separate lines in a Go struct declaration, leaving their alignment to gofmt.
- [align-go-trailing-comments] Leave the alignment of trailing comments on adjacent Go lines to gofmt.
- [space-switch-bodies] Put one blank line before each case after the first in a new Go switch whose cases have several statements.
- [keep-go-else-attached] Put `else` on the same line as the preceding closing brace in a Go if statement with an else branch.
- [trail-go-binary-operators] Leave the operator at the end of the preceding line when breaking a Go binary expression across lines.
- [group-go-multiline-results] Put each result on its own line when a Go signature wraps its result list.
