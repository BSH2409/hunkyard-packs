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
- [wrap-ts-union-members] Put each member of a wrapped TypeScript union on its own line, starting with a vertical bar.
- [space-ts-type-annotation-colons] Put one space after the colon of a TypeScript type annotation and none before it.
  prefer: const width: number = 2
  avoid: const width :number = 2
- [tight-ts-optional-marker] Put the question mark directly after the name in a TypeScript optional declaration.
  prefer: width?: number
  avoid: width ?: number
