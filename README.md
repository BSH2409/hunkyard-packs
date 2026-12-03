# Hunkyard packs

Rule packs for [Hunkyard](https://github.com/BSH2409/hunkyard) preferences.
A pack is a folder of short, checkable coding rules. Hunkyard imports the
rules and gives the relevant ones to your coding agent for each task. Your own
preferences and your repository's conventions always win over pack rules.

## Packs

| Pack | Layer | Surfaces | Rules |
| --- | --- | --- | --- |
| [software-developer](packs/software-developer) | generic | naming, testing, reviews, communication, security, performance | 46 |
| [architecture-design](packs/architecture-design) | domain | architecture, services, api, jobs | 33 |
| [database-design](packs/database-design) | domain | database, performance | 19 |
| [ruby](packs/ruby) | language | ruby, testing | 18 |

## Install

Packs use rule keys, which need a Hunkyard build newer than 2.0.0.

```bash
git clone https://github.com/BSH2409/hunkyard-packs.git
cd hunkyard-packs
hunkyard preferences pack import packs/software-developer --dry-run --json
hunkyard preferences pack import packs/software-developer --json
hunkyard preferences pack list --json
```

Import each pack you want. To update, pull this repository and import the
pack again: changed rules are updated in place, removed rules are removed.
To uninstall:

```bash
hunkyard preferences pack remove shared-software-developer --json
```

Hunkyard reads the pack from the folder you import, so keep the clone.

## Kits

A kit lists the packs that make up one kind of developer.
[`kits/developer.json`](kits/developer.json) names the packs of the general
developer kit. Hunkyard does not read kit files yet; install the listed packs
one by one.

## Pack format

```
packs/<name>/
  SKILL.md            what the pack is, and a "## References" list
  pack.json           name, version and content digest
  reference/
    <surface>.md      one rule per "- " bullet
```

- A reference file is named after the Hunkyard surface its rules belong to:
  `api`, `architecture`, `communication`, `database`, `devops`, `frontend`,
  `jobs`, `naming`, `performance`, `rails`, `reviews`, `ruby`, `security`,
  `services`, `testing`, `wordpress`.
- Only files linked under `## References` in `SKILL.md` are read.
- A bullet is `- [key] Rule text.` The key is lowercase letters, digits and
  hyphens, and unique within the pack. It identifies the rule across
  versions: rewording a rule keeps its key, and a key is never reused for a
  different rule.
- Rule text is at most 240 characters.

## Writing rules

- One rule is one directive an agent can follow and a reviewer can check.
  "Write clean code" fails; "Use guard clauses to return early" passes.
- A rule must change what an agent does. Leave out anything a formatter or
  linter already enforces.
- No explanations, history or "consider". If a rule needs a reason, put it in
  a short clause.
- Keep packs small: at most about 15 rules per surface. Hunkyard delivers
  rules under a token budget, and a long pack crowds out its own best rules.
- Generic packs name no language or framework. Language packs do not repeat
  generic rules.
- Bump `version` in every change to a pack: patch for rewording, minor for
  added rules, major for removed or reversed rules.

## Checking a change

`pack.json` holds a digest of the pack's content, so seal a pack after every
edit and check that every bullet became a rule:

```bash
hunkyard preferences pack seal packs/ruby \
  --name ruby --version 0.1.1 --author hunkyard --json
```

`skipped_invalid` must be 0. A bullet is skipped when its surface is unknown,
its key is already used in the pack, its text is too long, or it contains
something Hunkyard's privacy filter rejects (paths, addresses, secrets).

## Licence

MIT. See [LICENSE](LICENSE).
