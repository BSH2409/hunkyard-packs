---
surface: formatting
tier: edit
languages: python
---

- [wrap-growing-collections] When entries in a Python list or mapping literal change individually, lay out the literal one entry per line with a trailing comma.
- [space-python-key-values] After the colon in a single-line Python key-value pair, leave one space before the value.
  prefer: {"width": 2}
  avoid: {"width":  2}
- [stack-python-test-table-fields] In Python test tables formatted with Black, lay out rows with long or uneven values as multiline tuples or records with one value per line.
- [keep-python-singleton-tuple-comma] In a one-element Python tuple literal, place the comma inside parentheses.
  prefer: (width,)
  avoid: width,
- [tight-python-simple-slices] In a Python slice with simple bounds, put each colon next to the surrounding bounds without spaces.
  prefer: values[start:stop]
  avoid: values[start : stop]
- [balance-python-complex-slices] In a Python slice with a compound bound, use one space on each side of a colon that is next to a bound.
  prefer: values[start + 1 : stop]
  avoid: values[start + 1:stop]
- [separate-python-adjacent-strings] When using adjacent Python string literals to wrap long text, put each fragment on its own line inside parentheses.
