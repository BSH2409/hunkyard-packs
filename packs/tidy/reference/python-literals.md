---
surface: formatting
tier: edit
languages: python
---

- [wrap-growing-collections] Put each entry of a Python list or dict that spans lines on its own line with a trailing comma, except in rows of short numbers.
- [stack-python-test-table-fields] Put each value of a Python test row on its own line when the row does not fit on one line.
- [keep-python-singleton-tuple-comma] Place the comma inside parentheses in a one-element Python tuple literal.
  prefer: (width,)
  avoid: width,
- [tight-python-simple-slices] Put each colon of a Python slice with simple bounds next to the bounds, without spaces.
  prefer: values[start:stop]
  avoid: values[start : stop]
- [balance-python-complex-slices] Put one space on each side of the colon in a Python slice with a compound bound, and none where a bound is omitted.
  prefer: values[start + 1 : stop]
  avoid: values[start + 1:stop]
- [separate-python-adjacent-strings] Put each fragment on its own line inside parentheses when wrapping long text with adjacent Python string literals.
- [space-python-key-values] Leave one space after the colon, before the value, in a single-line Python key-value pair.
  prefer: {"width": 2}
  avoid: {"width":  2}
