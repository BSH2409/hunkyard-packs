---
surface: formatting
tier: edit
languages: python
---

- [wrap-from-imports] Use parentheses with one imported name per line when a Python `from` import wraps.
- [parenthesize-context-managers] Wrap a long `with` statement that has several context managers inside parentheses, one per line, in Python 3.10 or later.
- [use-python-implicit-continuation] Wrap a long Python expression inside parentheses, brackets or braces instead of with a backslash.
- [lead-python-binary-operators] Start the continuation line with the operator when wrapping a Python expression at a binary operator.
- [wrap-comprehension-clauses] Begin each `for` and `if` clause of a wrapped Python comprehension on its own continuation line.
- [space-python-top-level] Leave two blank lines before a top-level Python function or class, above its first decorator or attached comment.
- [space-python-methods] Leave one blank line between the methods of a Python class.
- [tight-python-delimiters] Omit padding immediately inside parentheses, square brackets and braces in single-line Python expressions.
  prefer: resize(box[0], {"width": 2})
  avoid: resize( box[ 0 ], { "width": 2 } )
- [tight-python-keyword-arguments] Put the keyword argument's value directly after the equals sign without padding in Python calls.
  prefer: resize(width=2)
  avoid: resize(width = 2)
- [space-python-annotated-defaults] Put one space on each side of the equals sign in an annotated parameter default in a Python signature.
  prefer: def resize(width: int = 2):
  avoid: def resize(width: int=2):
- [space-python-local-assignments] Put one space on each side of `=` in Python assignments, without padding related ones into columns.
  prefer: limit = 5
  avoid: limit   = 5
