---
surface: formatting
tier: edit
languages: go
---

- [group-go-package-constants] Declare related Go package constants in one parenthesized `const` group.
- [group-receiver-methods] Keep the methods of each type together in a Go file with several receiver types.
- [group-related-package-vars] Put Go package variables that serve one purpose in one parenthesized `var` group.
- [separate-embedded-fields] Put the embedded fields of a new Go struct in their own group at the top, above the named fields.
- [place-interface-assertions] Place a Go interface conformance assertion beside the type whose method set it checks.
- [group-go-imports] Put standard-library paths first in a group separated by a blank line from other paths in Go import blocks.
- [place-go-declarations-before-functions] Put a new Go file's package-level types and values before the functions that use them, with a type's constructor and methods right after it.
- [place-go-free-helpers] Put standalone private helpers for a Go receiver group below its methods.
- [place-constructor] Place a Go type's constructor between the type declaration and its methods.
- [order-go-receiver-methods] Put a Go type's exported methods before its unexported ones.
