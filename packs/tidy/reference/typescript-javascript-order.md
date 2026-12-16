---
surface: formatting
tier: edit
languages: typescript, javascript
---

- [group-js-import-sources] Separate independent package imports from following relative imports with a blank line in JavaScript and TypeScript modules.
- [group-js-import-bindings] List independent named imports from the same module in one import declaration for that import kind.
  prefer: import { left, right } from './bounds.js';
  avoid: import { left } from './bounds.js'; import { right } from './bounds.js';
- [group-class-fields] Place fields together above the constructor if doing so preserves the class body's evaluation order in new classes.
- [separate-constructor] Separate a class constructor from its adjacent members with one blank line.
- [order-js-class-methods] Put public methods before private helpers whose definitions can move independently in a new JavaScript or TypeScript class.
- [pair-js-accessors] Put a JavaScript or TypeScript property's setter directly after its getter when they can move independently.
- [place-js-exported-functions] Put exported functions above their module-local helpers in a JavaScript or TypeScript module with independently movable function declarations.
- [order-jsx-props] Put identifying props first, ordinary props next and event handlers last when new JSX props have no spreads or order-dependent expressions.
  prefer: <Panel key={id} title={title} onClose={close} />
  avoid: <Panel onClose={close} key={id} title={title} />
- [separate-listener-registrations] Put a blank line between those registrations when several listener registrations have inline block handlers.
- [group-prettier-constant-declarations] Give related JavaScript or TypeScript constants or variables formatted with Prettier adjacent declarations at the same indentation, without column padding.
