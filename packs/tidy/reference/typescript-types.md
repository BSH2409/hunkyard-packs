---
surface: formatting
tier: edit
languages: typescript
---

- [group-ts-type-imports] When a TypeScript file already has separate `import type` declarations, group them immediately below their corresponding value-import group.
- [order-ts-signature-overloads] In a new TypeScript overload set with overlapping signatures, put the most specific signatures first.
- [order-ts-interface-members] In a new TypeScript interface, put data properties before method signatures when the members can be ordered independently.
- [order-ts-required-members] When a TypeScript object type has an independent group of data properties, list required properties before optional properties.
  prefer: { width: number; height?: number }
  avoid: { height?: number; width: number }
- [wrap-ts-union-members] When a TypeScript union wraps, put each member on its own line starting with a vertical bar.
- [wrap-ts-intersection-members] When a TypeScript intersection wraps, put each member on its own line starting with an ampersand.
- [space-ts-type-annotation-colons] In a TypeScript type annotation, put one space after the colon and none before it.
  prefer: const width: number = 2
  avoid: const width :number = 2
- [tight-ts-optional-marker] In a TypeScript optional declaration, put the question mark directly after the name.
  prefer: width?: number
  avoid: width ?: number
