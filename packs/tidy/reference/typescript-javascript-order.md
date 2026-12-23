---
surface: formatting
tier: edit
languages: typescript, javascript
---

- [group-js-import-sources] Separate package imports from the relative imports below them with a blank line in JavaScript and TypeScript.
- [group-class-fields] Declare the fields of a new class together above its constructor.
- [separate-constructor] Separate a class constructor from its adjacent members with one blank line.
- [order-js-class-methods] Put public methods before private helpers in a new JavaScript or TypeScript class.
- [pair-js-accessors] Put a property's setter directly after its getter.
- [place-js-exported-functions] Put exported functions above their local helpers in a new JavaScript or TypeScript module that uses function declarations.
- [order-jsx-props] Order the props of a new JSX element as `key`, `ref` and `id`, then ordinary props, then event handlers, unless a spread makes the order matter.
  prefer: <Panel key={id} title={title} onClose={close} />
  avoid: <Panel onClose={close} key={id} title={title} />
- [separate-listener-registrations] Put a blank line between consecutive listener registrations that have multiline inline handlers.
- [group-prettier-constant-declarations] Declare related constants on consecutive lines, without padding their values into columns, in files formatted with Prettier.
- [group-js-import-bindings] Import several names from one module in one declaration.
  prefer: import { left, right } from './bounds.js';
  avoid: import { left } from './bounds.js'; import { right } from './bounds.js';
