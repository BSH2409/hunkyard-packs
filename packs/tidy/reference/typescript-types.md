---
surface: formatting
tier: edit
languages: typescript
---

- [group-ts-type-imports] Put a module's separate `import type` line directly below its value import, when it has one, in TypeScript.
- [order-ts-signature-overloads] Put the most specific signature first in a new TypeScript overload set.
- [order-ts-interface-members] Put data properties before method signatures in a new TypeScript interface.
- [order-ts-required-members] List required properties before optional ones in a new TypeScript object type.
  prefer: { width: number; height?: number }
  avoid: { height?: number; width: number }
- [wrap-ts-intersection-members] Put each member of a wrapped TypeScript intersection on its own line, starting with an ampersand.
