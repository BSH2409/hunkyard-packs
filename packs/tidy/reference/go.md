---
surface: formatting
tier: edit
languages: go
---

- [group-receiver-methods] In Go files with methods on several receiver types, keep each type's methods together.
- [place-constructor] In Go files that define a type and its constructor, place the constructor between the type declaration and its methods.
- [group-related-package-vars] When Go package variables serve the same purpose and their initializer order can be preserved, put them in one parenthesized `var` group.
- [separate-embedded-fields] In a new Go struct with embedded and named fields, put the embedded fields in their own group at the top.
- [place-interface-assertions] When declaring a Go interface conformance assertion, place it beside the type whose method set it checks.
- [group-go-imports] In Go import blocks, put standard-library paths first in a group separated by a blank line from other paths.
- [place-go-declarations-before-functions] In a new Go file, put its package-level types and values before the functions that use them, keeping related type sections together.
- [order-go-receiver-methods] Within a Go receiver's method group, put exported methods before unexported methods.
- [place-go-free-helpers] In a Go file with a receiver group, put standalone private helpers for that group below its methods.
- [group-go-package-constants] When related Go package constants have explicit independent values, declare them in one parenthesized `const` group.
