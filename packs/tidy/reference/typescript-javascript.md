---
surface: formatting
tier: edit
languages: typescript, javascript
---

- [break-wrapped-chains] Start each chained call of a wrapped method chain on its own line with a leading dot or optional-chain operator.
- [wrap-renamed-bindings] Put one binding on each line when an object destructuring renames several bindings.
- [stack-jsx-siblings] Place sibling JSX elements that have props or children of their own on separate lines, without changing rendered whitespace.
- [wrap-template-interpolations] Break a long template literal inside a long `${…}` expression, so that the text it produces stays the same.
- [brace-js-control-bodies] Put braces around the body of each new JavaScript or TypeScript `if` statement and loop, even for one statement.
- [stack-prettier-object-properties] Start the first property of an object on the line below its opening brace when you want Prettier to keep the object expanded.
- [stack-prettier-table-fields] Write a JavaScript or TypeScript test table as multiline objects when its rows do not fit on one line.
- [expand-jsx-props] Put each prop on its own line when a JSX opening tag has several props with object or function expressions.
- [attach-js-continuation-keywords] Put `else`, `catch` and `finally` on the line of the preceding closing brace in JavaScript and TypeScript.
- [space-js-object-braces] Leave one space inside each brace of a nonempty single-line JavaScript or TypeScript object literal.
  prefer: { width: 2 }
  avoid: {width: 2}
- [tight-js-array-brackets] Place entries next to the brackets without padding in a single-line JavaScript or TypeScript array literal.
  prefer: [2, 4]
  avoid: [ 2, 4 ]
- [keep-js-return-expression-attached] Keep the first token of a wrapped JavaScript or TypeScript return expression on the same line as `return`.
