# Contributing to Hunkyard packs

## Before you start

For a reworded rule, a fixed example or a small addition to an existing pack,
open a PR directly. For a new pack, a new kit, or a change that removes or
reverses rules, open an issue first so we can agree on the scope.

## Making a change

- Follow the [pack format](README.md#pack-format) and the
  [rule-writing convention](README.md#writing-rules).
- Keep a rule's key when you reword it, and never reuse a key for a different
  rule.
- Seal every pack you change and bump its version as described in
  [Checking a change](README.md#checking-a-change). `skipped_invalid` must be 0
  and `wording` empty.
- Update the pack and kit tables in the README when a pack's rule count, name
  or loading tier changes.
- Credit the source of borrowed rules in the
  [engineering coverage map](docs/engineering-coverage.md).

Rules are read by coding agents as instructions. Leave out anything that would
have an agent leak secrets, skip authorization or run destructive commands
without approval. Don't include credentials, customer data or private
repository details in rules or examples.
