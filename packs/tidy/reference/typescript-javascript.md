---
surface: formatting
tier: edit
languages: typescript, javascript
---

- [break-wrapped-chains] Start each chained call of a wrapped method chain on its own line with a leading dot or optional-chain operator.
- [wrap-renamed-bindings] Put one binding on each line when object destructuring contains multiple renamed bindings.
- [expand-jsx-props] Put each prop on its own line when a JSX opening tag has multiple props with object or function expressions.
- [stack-jsx-siblings] Place sibling JSX elements that have props or children of their own on separate lines, without changing rendered whitespace.
- [wrap-template-interpolations] Break the expression inside `${…}` so the literal text stays unchanged when a template interpolation wraps.
- [brace-js-control-bodies] Enclose the body of new JavaScript or TypeScript `if` statements and loops in braces, even when it has one statement.
- [attach-js-continuation-keywords] Put `else`, `catch` and `finally` on the same line as the preceding closing brace in JavaScript and TypeScript blocks.
- [space-js-object-braces] Leave one space inside each brace of a nonempty single-line JavaScript or TypeScript object literal.
  prefer: { width: 2 }
  avoid: {width: 2}
- [tight-js-array-brackets] Place entries next to the brackets without padding in a single-line JavaScript or TypeScript array literal.
  prefer: [2, 4]
  avoid: [ 2, 4 ]
- [keep-js-return-expression-attached] Keep the first token of a wrapped JavaScript or TypeScript return expression on the same line as `return`.
- [stack-prettier-object-properties] Put the first property of a JavaScript or TypeScript object that Prettier lays out vertically on the line below the opening brace.
- [stack-prettier-table-fields] Use multiline object rows for cases with long or uneven fields when designing a JavaScript or TypeScript test table under Prettier.
