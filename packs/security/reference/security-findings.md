---
surface: reviews
tier: prompt
languages: all
---

- [read-existing-defenses-before-reporting] Read the validation, encoding and parameter binding already on the path, including framework defaults such as template auto-escaping, before reporting an injection finding.
- [state-attack-path] State the attacker's entry point, the privileges and preconditions required, and the path from input to sink in each security finding.
  prefer: Any signed-in user can POST /exports with path=../../x; export_file() joins it unchecked into open().
  avoid: Possible path traversal in export_file().
- [label-unconfirmed-findings] Label a security finding whose path you could not trace end to end as unconfirmed and name the link you could not verify.
- [rate-severity-by-exploitability] Rate a finding's severity from who can reach it, the privileges and interaction it needs and what it exposes or disrupts, instead of from the vulnerability class.
