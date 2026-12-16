---
name: pack-writer
description: Use when adding, rewording, reorganising or reviewing rule packs, reference files, kits or pack metadata in the hunkyard-packs repository. Writes rules to the repository's rule-writing guide, seals each changed pack with the right version bump, and keeps the README, kits and coverage map in step.
---

# Pack writer

Write and change the rule packs in this repository so that every rule follows
the rule-writing guide and every pack seals cleanly.

## Read first

- `docs/rule-writing.md`: the convention for every rule you write or reword,
  and how to lay out a reference file. This skill does not restate it.
- `README.md`, section "Pack format", for headers, tiers and surfaces.
- `CONTRIBUTING.md`: a new pack, or a change that removes or reverses rules,
  starts with an issue agreeing the scope.
- For a change to an existing pack, its `SKILL.md`, `pack.json` and the
  reference files you touch, so new rules use the pack's terms and nothing
  duplicates an existing rule.

## Layout

```
packs/<name>/
  SKILL.md        front matter name and description, a title, one line, "## References"
  pack.json       manifest; seal writes the digest, files and rules
  reference/<topic>.md
```

- Reference file names match `[a-z0-9-]+.md`; seal rejects any other link.
  `SKILL.md`'s "## References" list links every reference file.
- A reference file starts with a header (`surface`, `tier`, and for `edit`
  files `languages` and `paths`), then one bullet per rule:

```
- [wrap-contract-errors] Use `%w` in `fmt.Errorf` when adding context to a returned error whose cause callers are meant to inspect.
  prefer: fmt.Errorf("load record: %w", err)
  avoid: fmt.Errorf("load record: %v", err)
```

- `tier`: `edit` for rules about code in a language or path, delivered with
  the edit; `prompt` for process and design rules the agent reads on demand;
  `core` only for the few rules every session needs, at most 3 per pack.
- Keys are short kebab-case names of the behaviour. A reworded rule keeps its
  key; a key is never reused for a different rule.
- Rules are read by agents as instructions. Leave out anything that would have
  an agent leak secrets, skip authorisation or run destructive commands
  without approval, and keep credentials, customer data, private names and
  private repository details out of rules, examples and commit messages.

## A new pack

1. Open an issue for the scope first, as CONTRIBUTING asks.
2. Create `packs/<name>/` with `SKILL.md` and the reference files.
3. Write a starter `pack.json`; seal refuses a manifest without the first
   three fields:

   ```json
   {
     "schema_version": 1,
     "name": "<name>",
     "version": "0.1.0",
     "title": "<short title>",
     "emoji": "<one emoji>",
     "lines": ["<five short status lines, each with {n}>"]
   }
   ```

4. Seal at `0.1.0`.
5. Add the pack to the README's pack table (name, title, rule count, tiers),
   to `kits/full.json` (with `"optional": true` for a language or framework
   pack), and to each themed kit it belongs in.
6. Credit borrowed sources in `docs/engineering-coverage.md`.

## Sealing

Seal every pack you change, with a version bump: patch for rewording, minor
for added rules, major for removed or reversed rules.

```bash
hunkyard preferences pack seal packs/<name> \
  --name <name> --version <new version> [--author <author>] --json
```

Seal replaces the author in `pack.json` with `--author`, or drops it when the
flag is missing: pass the pack's existing `author` value exactly, and leave the
flag out only for a pack that has none. Seal after the last edit; the digest
covers the pack's content.

Read the result as `docs/rule-writing.md` ("Checking a rule") describes:
`skipped_invalid` 0, an empty `wording` list, and file and rule counts that
match what you wrote. Fix and seal again until they do.

Check how the pack installs without changing the local store:

```bash
hunkyard preferences pack import packs/<name> --dry-run --json
```

## Before handing off

- Every changed pack is sealed with its new version and a clean result.
- README tables and kits match the packs' names, rule counts and tiers.
- Reworded rules keep their keys; no key is reused.
- The pull request lists the sealed packs with their versions and confirms
  `skipped_invalid` 0 and empty `wording`, as the template asks.
