---
surface: formatting
tier: edit
languages: typescript, javascript
---

- [group-js-import-sources] In JavaScript and TypeScript modules, separate independent package imports from following relative imports with a blank line.
- [group-js-import-bindings] When independent named imports come from the same module, list their bindings in one import declaration for that import kind.
  prefer: import { left, right } from './bounds.js';
  avoid: import { left } from './bounds.js'; import { right } from './bounds.js';
- [group-class-fields] In new classes, place fields together above the constructor if doing so preserves the class body's evaluation order.
- [separate-constructor] Separate a class constructor from its adjacent members with one blank line.
- [order-js-class-methods] In a new JavaScript or TypeScript class, put public methods before private helpers whose definitions can move independently.
- [pair-js-accessors] When a JavaScript or TypeScript property has a getter and a setter that can move independently, put its setter directly after its getter.
- [place-js-exported-functions] In a JavaScript or TypeScript module with independently movable function declarations, put exported functions above their module-local helpers.
- [order-jsx-props] When new JSX props have no spreads or order-dependent expressions, put identifying props first, ordinary props next and event handlers last.
  prefer: <Panel key={id} title={title} onClose={close} />
  avoid: <Panel onClose={close} key={id} title={title} />
- [separate-listener-registrations] When several listener registrations have inline block handlers, put a blank line between those registrations.
- [group-prettier-constant-declarations] When related JavaScript or TypeScript constants or variables are formatted with Prettier, give them adjacent declarations at the same indentation without column padding.
