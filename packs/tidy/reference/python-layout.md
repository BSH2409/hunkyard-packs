---
surface: formatting
tier: edit
languages: python
---

- [wrap-from-imports] When a Python `from` import wraps, use parentheses with one imported name per line.
- [parenthesize-context-managers] In Python 3.10 or later, wrap a `with` statement containing several context managers across parenthesized lines when the header exceeds the file's line width.
- [wrap-comprehension-clauses] When a Python comprehension wraps, begin each `for` and `if` clause on its own continuation line.
- [use-python-implicit-continuation] When a Python expression needs a line break, use implicit continuation inside delimiters where the grammar allows it.
- [lead-python-binary-operators] When wrapping a new Python expression at a binary operator, put the operator at the start of the continuation line.
- [space-python-top-level] When a top-level Python function or class follows another statement, leave two blank lines before its first decorator or header.
- [space-python-methods] Between Python method definitions in the same class, leave one blank line before the next method's decorators or header.
- [tight-python-delimiters] In single-line Python expressions, omit padding immediately inside parentheses, square brackets and braces.
  prefer: resize(box[0], {"width": 2})
  avoid: resize( box[ 0 ], { "width": 2 } )
- [tight-python-keyword-arguments] In Python calls, put the keyword argument's value directly after the equals sign without padding.
  prefer: resize(width=2)
  avoid: resize(width = 2)
- [space-python-annotated-defaults] In Python signatures, put one space on each side of the equals sign in an annotated parameter default.
  prefer: def resize(width: int = 2):
  avoid: def resize(width: int=2):
- [space-python-local-assignments] Between a Python assignment operator and each operand, use one space even across related assignments.
  prefer: limit = 5
  avoid: limit   = 5
