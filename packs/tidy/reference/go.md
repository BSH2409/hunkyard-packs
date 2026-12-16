---
surface: formatting
tier: edit
languages: go
---

- [group-receiver-methods] Keep each type's methods together in a Go file with methods on several receiver types.
- [place-constructor] Place a Go type's constructor between the type declaration and its methods.
- [group-related-package-vars] Put Go package variables that serve the same purpose in one parenthesized `var` group when their initializer order can be preserved.
- [separate-embedded-fields] Put the embedded fields of a new Go struct in their own group at the top, above the named fields.
- [place-interface-assertions] Place a Go interface conformance assertion beside the type whose method set it checks.
- [group-go-imports] Put standard-library paths first in a group separated by a blank line from other paths in Go import blocks.
- [place-go-declarations-before-functions] Put a new Go file's package-level types and values before the functions that use them, keeping related type sections together.
- [order-go-receiver-methods] Within a Go receiver's method group, put exported methods before unexported methods.
- [place-go-free-helpers] Put standalone private helpers for a Go receiver group below its methods.
- [group-go-package-constants] Declare related Go package constants with explicit independent values in one parenthesized `const` group.
