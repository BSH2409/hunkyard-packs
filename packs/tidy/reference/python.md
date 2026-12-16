---
surface: formatting
tier: edit
languages: python
---

- [group-python-imports] Group standard library, third-party and local imports in that order with a blank line between groups when load order permits in a Python module's import section.
- [place-python-import-section] Put a new Python module's ordinary top-level imports after the module header and before the definitions that use them.
- [place-python-dunder-metadata] Put a new Python module's literal dunder metadata between the docstring or future imports and the ordinary imports.
- [place-module-constants] Put a new Python module's constants together after the imports and before the definitions that use them.
- [place-class-attributes] Collect a new Python class's attributes before its method definitions unless a class-body dependency dictates their position.
- [place-python-init] Put `__init__` before the ordinary instance methods of a new Python class.
- [order-python-method-visibility] Put public methods before private helpers when the definitions can move independently in a new Python class.
- [place-main-guard] Place the guard after the top-level function and class definitions in a new Python module with a main guard.
- [split-python-module-imports] Put one module on each line when importing several modules with plain Python `import`.
- [separate-python-type-checking-imports] Place a Python `TYPE_CHECKING` block after the ordinary import section when its bindings can move independently.
