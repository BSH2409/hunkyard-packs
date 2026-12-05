---
surface: formatting
tier: edit
languages: python
---

- [group-python-imports] In a Python module's import section, group standard library, third-party and local imports in that order with a blank line between groups when load order permits.
- [place-python-import-section] In a new Python module, put ordinary top-level imports after the module header and before definitions that use them.
- [place-python-dunder-metadata] When a new Python module has literal dunder metadata, put it between the docstring or future imports and the ordinary imports.
- [place-module-constants] In a new Python module, put constants together after the imports and before definitions that use them.
- [place-class-attributes] In a new Python class, collect class attributes before the method definitions unless a class-body dependency dictates their position.
- [place-python-init] In a new Python class with an initializer, put `__init__` before its ordinary instance methods.
- [order-python-method-visibility] In a new Python class, put public methods before private helpers when the definitions can move independently.
- [place-main-guard] In a new Python module with a main guard, place the guard after the top-level function and class definitions.
- [split-python-module-imports] When importing several modules with plain Python `import`, put one module on each line.
- [separate-python-type-checking-imports] When Python imports are already guarded by `TYPE_CHECKING`, place the guarded block after the ordinary import section if its bindings can move independently.
