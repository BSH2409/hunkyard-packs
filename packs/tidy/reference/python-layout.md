---
surface: formatting
tier: edit
languages: python
---

- [wrap-from-imports] Use parentheses with one imported name per line when a Python `from` import wraps.
- [parenthesize-context-managers] Wrap a `with` statement containing several context managers across parenthesized lines when the header exceeds the file's line width in Python 3.10 or later.
- [wrap-comprehension-clauses] Begin each `for` and `if` clause of a wrapped Python comprehension on its own continuation line.
- [use-python-implicit-continuation] Break a Python expression with implicit continuation inside delimiters where the grammar allows it.
- [lead-python-binary-operators] Put the operator at the start of the continuation line when wrapping a new Python expression at a binary operator.
- [space-python-top-level] Leave two blank lines before a top-level Python function's or class's first decorator or header when it follows another statement.
- [space-python-methods] Between Python method definitions in the same class, leave one blank line before the next method's decorators or header.
- [tight-python-delimiters] Omit padding immediately inside parentheses, square brackets and braces in single-line Python expressions.
  prefer: resize(box[0], {"width": 2})
  avoid: resize( box[ 0 ], { "width": 2 } )
- [tight-python-keyword-arguments] Put the keyword argument's value directly after the equals sign without padding in Python calls.
  prefer: resize(width=2)
  avoid: resize(width = 2)
- [space-python-annotated-defaults] Put one space on each side of the equals sign in an annotated parameter default in a Python signature.
  prefer: def resize(width: int = 2):
  avoid: def resize(width: int=2):
- [space-python-local-assignments] Between a Python assignment operator and each operand, use one space even across related assignments.
  prefer: limit = 5
  avoid: limit   = 5
