---
surface: formatting
tier: edit
languages: python
---

- [wrap-growing-collections] Lay out the literal one entry per line with a trailing comma when entries in a Python list or mapping literal change individually.
- [space-python-key-values] Leave one space after the colon, before the value, in a single-line Python key-value pair.
  prefer: {"width": 2}
  avoid: {"width":  2}
- [stack-python-test-table-fields] Lay out rows with long or uneven values as multiline tuples or records with one value per line in Python test tables formatted with Black.
- [keep-python-singleton-tuple-comma] Place the comma inside parentheses in a one-element Python tuple literal.
  prefer: (width,)
  avoid: width,
- [tight-python-simple-slices] Put each colon of a Python slice with simple bounds next to the bounds, without spaces.
  prefer: values[start:stop]
  avoid: values[start : stop]
- [balance-python-complex-slices] Put one space on each side of a colon next to a compound bound in a Python slice.
  prefer: values[start + 1 : stop]
  avoid: values[start + 1:stop]
- [separate-python-adjacent-strings] Put each fragment on its own line inside parentheses when wrapping long text with adjacent Python string literals.
