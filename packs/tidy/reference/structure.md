---
surface: formatting
tier: edit
languages: all
---

- [show-execution-steps] When drafting a function, express distinct low-level steps as named operations so the body reads at one level of abstraction.
- [limit-control-nesting] When nested conditionals, loops or exception handlers make a new function's main path hard to follow, give the inner operation a name.
- [separate-phases] When a function has distinct phases at the same indentation level, put a single blank line between their statement groups.
- [paragraph-guards] When other statements border a guard clause in the same block, separate the guard from them with a blank line on each side.
- [wrap-long-signatures] When a signature does not fit within the line width, put one parameter on each line.
- [wrap-sequence-items] When a collection literal or argument list wraps, put one item per line.
- [wrap-boolean-clauses] When a boolean expression wraps, break at its boolean operators with one clause per line.
- [separate-statements] When writing consecutive statements in a block, put each on its own line instead of chaining them with statement separators.
- [wrap-inline-callbacks] When an inline callback contains multiple statements, place its body on separate indented lines.
