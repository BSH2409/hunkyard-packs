---
surface: formatting
tier: edit
languages: python
---

- [place-python-dunder-metadata] Put a new Python module's metadata such as `__version__` after the docstring and `__future__` imports, and before the other imports.
- [place-module-constants] Put a new Python module's constants together after the imports, unless they depend on a later definition.
- [order-python-method-visibility] Put public methods before private helpers in a new Python class.
- [split-python-module-imports] Put one module on each line when importing several modules with plain Python `import`.
- [separate-python-type-checking-imports] Place a Python `TYPE_CHECKING` block after the ordinary imports.
