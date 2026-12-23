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
- [group-python-imports] Group Python imports as standard library, third-party and local, with a blank line between groups.
- [place-python-import-section] Put a new Python module's ordinary top-level imports after the module header and before the definitions that use them.
- [place-class-attributes] Collect a new Python class's attributes before its method definitions unless a class-body dependency dictates their position.
- [place-python-init] Put `__init__` before the ordinary instance methods of a new Python class.
- [place-main-guard] Place the guard after the top-level function and class definitions in a new Python module with a main guard.
