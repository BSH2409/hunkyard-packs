---
name: pack-writer
description: Use when adding, rewording, reorganising or reviewing rule packs, reference files, kits or pack metadata in the hunkyard-packs repository. Writes rules to the repository's rule-writing guide, seals each changed pack with the right version bump, and keeps the README, kits and coverage map in step.
---

# Pack writer

Write and change the rule packs in this repository so that every rule follows
the rule-writing convention and every pack seals cleanly.

## Read first

- `docs/rule-writing.md`: the convention, pack-file guidance and the research
  behind it. Follow it for every rule you write or reword.
- `README.md`, sections "Pack format" and "Writing rules".
- `CONTRIBUTING.md`: what a change must include.
- For a change to an existing pack, its `SKILL.md`, `pack.json` and the
  reference files you touch, so new rules match the pack's terms and nothing
  duplicates an existing rule.

## Layout

```
packs/<name>/
  SKILL.md        front matter name and description, a title, one line, "## References"
  pack.json       written by seal; you set title, emoji and lines
  reference/<topic>.md
```

A reference file starts with a header, then one bullet per rule:

```
---
surface: errors
tier: edit
languages: go
paths: internal/**
---

- [wrap-contract-errors] Use `%w` in `fmt.Errorf` when adding context to a returned error whose cause callers are meant to inspect.
  prefer: fmt.Errorf("load record: %w", err)
  avoid: fmt.Errorf("load record: %v", err)
```

- `tier`: `edit` for rules about code in a language or path, delivered with
  the edit; `prompt` for process and design rules the agent reads on demand;
  `core` only for the few rules every session needs, at most 3 per pack.
- `surface`: one of the surfaces the README lists.
- `languages` and `paths` scope an `edit` file; with both, both must match.
- Keys are short kebab-case names of the behaviour. A reworded rule keeps its
  key; a key is never reused for a different rule.

## Writing a rule

Follow `docs/rule-writing.md`. In short: one imperative sentence that starts
with the verb, the condition after the action, a named replacement for
anything forbidden, wording a reviewer can check, no emphasis or hedges, at
most 240 characters. Give a `prefer`/`avoid` pair only when the pattern is
easier to show than to say, each side one line of generic code.

Keep a reference file to about 12 rules, most important first. Leave out what
a capable agent never gets wrong, and anything a linter or formatter already
enforces.

Rules are read by agents as instructions. Leave out anything that would have
an agent leak secrets, skip authorisation or run destructive commands without
approval. No credentials, customer data, private names or private repository
details in rules, examples or commit messages.

## A new pack

1. Create `packs/<name>/` with `SKILL.md` and the reference files. The
   `SKILL.md` references list links every reference file.
2. Choose a short title and one emoji, and write five `lines` for
   `pack.json`: short, light status lines with `{n}`, in the style of the
   existing packs.
3. Seal at version `0.1.0`.
4. Add the pack to the README's pack table (name, title, rule count, tiers)
   and, when it fits one, to a kit in `kits/`.
5. Credit borrowed sources in `docs/engineering-coverage.md`.

## Sealing

Seal every pack you change, with a version bump: patch for rewording, minor
for added rules, major for removed or reversed rules.

```bash
hunkyard preferences pack seal packs/<name> \
  --name <name> --version <new version> --author hunkyard --json
```

Pass `--author` only when the pack's `pack.json` already has one. The result
must show `skipped_invalid` 0 and an empty `wording` list; fix and seal again
until it does. Seal after the last edit: the digest covers the pack's content.

Check how the pack installs without changing the local store:

```bash
hunkyard preferences pack import packs/<name> --dry-run --json
```

## Before handing off

- Every changed pack is sealed with its new version and a clean result.
- README tables match the rule counts, names and tiers.
- Rule keys of reworded rules are unchanged; no key is reused.
- The pull request lists the sealed packs with their versions and confirms
  `skipped_invalid` 0 and empty `wording`, as the template asks.
