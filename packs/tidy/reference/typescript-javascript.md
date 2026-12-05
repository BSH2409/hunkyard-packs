---
surface: formatting
tier: edit
languages: typescript, javascript
---

- [break-wrapped-chains] When a method chain wraps, start each chained call on its own line with a leading dot or optional-chain operator.
- [wrap-renamed-bindings] When object destructuring contains multiple renamed bindings, put one binding on each line.
- [expand-jsx-props] When a JSX opening tag has multiple props with object or function expressions, put each prop on its own line.
- [stack-jsx-siblings] When sibling JSX elements have props or children of their own, place each sibling on a separate line without changing rendered whitespace.
- [wrap-template-interpolations] When a template interpolation wraps, break the expression inside `${…}` so the literal text stays unchanged.
- [brace-js-control-bodies] In new JavaScript or TypeScript `if` statements and loops, enclose the body in braces even when it has one statement.
- [attach-js-continuation-keywords] In JavaScript and TypeScript blocks, put `else`, `catch` and `finally` on the same line as the preceding closing brace.
- [space-js-object-braces] In a nonempty single-line JavaScript or TypeScript object literal, leave one space inside each brace.
  prefer: { width: 2 }
  avoid: {width: 2}
- [tight-js-array-brackets] In a single-line JavaScript or TypeScript array literal, place entries next to the brackets without padding.
  prefer: [2, 4]
  avoid: [ 2, 4 ]
- [keep-js-return-expression-attached] When a JavaScript or TypeScript return expression wraps, keep its first token on the same line as `return`.
- [stack-prettier-object-properties] When a JavaScript or TypeScript object under Prettier needs vertical layout, put its first property on the line below the opening brace.
- [stack-prettier-table-fields] When designing a JavaScript or TypeScript test table under Prettier, use multiline object rows for cases with long or uneven fields.
