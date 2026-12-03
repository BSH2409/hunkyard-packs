# Naming

- [domain-terms] Name things with the term the domain and the surrounding code already use; do not introduce a synonym for an existing concept.
- [name-the-effect] Name a function for everything it does: a function that writes, sends or deletes must not be named like a read.
- [no-vague-nouns] Replace vague names such as data, info, manager, helper and util with the specific thing the value or module holds or does.
- [units-in-names] Put the unit in the name when a number could be misread, such as timeout_ms or size_bytes.
- [boolean-names] Name a boolean as a statement that is true or false, and avoid negated names such as not_ready or disable_cache.
- [scope-length] Match name length to scope: short names for a few lines, full descriptive names for anything exported or long-lived.
- [rename-on-change] When a change alters what a function or value means, rename it in the same change.
