---
surface: formatting
tier: edit
languages: typescript
---

- [group-ts-type-imports] Group separate `import type` declarations in a TypeScript file immediately below their corresponding value-import group.
- [order-ts-signature-overloads] Put the most specific signatures first in a new TypeScript overload set with overlapping signatures.
- [order-ts-interface-members] Put data properties before method signatures when the members can be ordered independently in a new TypeScript interface.
- [order-ts-required-members] List required properties before optional properties when a TypeScript object type has an independent group of data properties.
  prefer: { width: number; height?: number }
  avoid: { height?: number; width: number }
- [wrap-ts-union-members] Put each member of a wrapped TypeScript union on its own line, starting with a vertical bar.
- [wrap-ts-intersection-members] Put each member of a wrapped TypeScript intersection on its own line, starting with an ampersand.
- [space-ts-type-annotation-colons] Put one space after the colon of a TypeScript type annotation and none before it.
  prefer: const width: number = 2
  avoid: const width :number = 2
- [tight-ts-optional-marker] Put the question mark directly after the name in a TypeScript optional declaration.
  prefer: width?: number
  avoid: width ?: number
