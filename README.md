# Hunkyard packs

Rule packs for [Hunkyard](https://github.com/BSH2409/hunkyard) preferences.
A pack is a folder of short, checkable coding rules. Hunkyard imports the
rules and gives your coding agent the ones that matter for what it is doing:
a few at session start, the rules for a file when the agent edits it, and
the rules for a topic when your request is about it. Your own preferences
and your repository's conventions always win over pack rules.

These packs need Hunkyard 2.0.0 or newer, which brought pack tiers, rule
keys and kits. Update with `hunkyard update`, or from 1.x with the installer.

## Packs

| Pack | Name | Rules | Loads |
| --- | --- | --- | --- |
| `accessibility` | ♿ Accessibility | 13 | prompt |
| `angular` | 🅰️ Change Detector | 18 | edit, prompt |
| `architecture` | 🏛️ Blueprint | 33 | prompt |
| `arkts` | 🌸 Harmony | 8 | edit |
| `comments` | 🤫 Quiet Code | 25 | core, edit, prompt |
| `conduct` | 🦺 Seatbelt | 21 | core, edit, prompt |
| `cpp` | ➕ RAII | 9 | edit |
| `csharp` | #️⃣ Sharp Edges | 9 | edit |
| `dart` | 🎯 Hot Reload | 18 | edit, prompt |
| `database` | 🗄️ Vault | 34 | prompt |
| `delivery` | 🚚 Delivery | 12 | prompt |
| `design-review` | 📐 Design Review | 11 | prompt |
| `errors` | 🧨 Tripwire | 18 | prompt |
| `fsharp` | 🟦 Pipeline | 9 | edit |
| `go` | 🐹 Gopher | 37 | edit |
| `investigation` | 🔎 Sherlock | 23 | prompt |
| `issue-management` | 📋 Issue Management | 9 | prompt |
| `java` | ☕ Bytecode | 11 | edit |
| `jobs` | 🌙 Night Shift | 24 | prompt |
| `kotlin` | 🟪 Null Safe | 15 | edit, prompt |
| `maintenance` | 🧰 Maintenance | 10 | prompt |
| `naming` | 🏷️ Namesmith | 23 | edit |
| `perl` | 🐪 Camel | 8 | edit |
| `php` | 🐘 Elephant | 9 | edit |
| `planning` | 🧭 Planning | 12 | prompt |
| `python` | 🐍 Pythonista | 22 | edit, prompt |
| `rails` | 🛤️ Railway | 35 | edit |
| `react` | ⚛️ Reconciler | 27 | edit, prompt |
| `react-native` | 📱 Native Bridge | 19 | edit, prompt |
| `reliability` | 🛟 Reliability | 12 | prompt |
| `reviews` | 🔍 Nitpicker | 25 | core, prompt |
| `ruby` | 💎 Rubyist | 25 | edit |
| `rust` | 🦀 Borrow Checker | 14 | edit |
| `scaling` | 📈 Headroom | 20 | prompt |
| `security` | 🔒 Paranoid | 217 | core, edit, prompt |
| `swift` | 🐦 Swiftly | 10 | edit |
| `teamwork` | 🤝 Teamwork | 12 | prompt |
| `testing` | 🧪 Lab Rat | 28 | edit, prompt |
| `tidy` | 📐 OCD | 153 | core, edit |
| `typescript` | 🔷 Strict Mode | 16 | edit |
| `vue` | 💚 Reactive | 30 | edit, prompt |
| `web` | 🌐 First Paint | 12 | edit |

`tidy` covers layout only, with a language-neutral part and parts for Ruby,
Go, Python and TypeScript/JavaScript; an edit loads only the parts for its
language. See the [engineering coverage map](docs/engineering-coverage.md)
for pack choices and the practitioner sources behind the rules.

## Kits

A kit installs the packs that make up one kind of developer.

| Kit | Name | Packs |
| --- | --- | --- |
| `full` | The Perfectionist | every pack (language and framework packs optional) |
| `craft` | The Craftsman | tidy, naming, comments, reviews, errors |
| `design` | The Architect | architecture, database, jobs, scaling, errors, planning, design-review |
| `delivery` | Software Delivery | issue-management, teamwork, testing, delivery, reliability, investigation, maintenance |
| `safety` | The Bouncer | security, conduct, testing |

## Install

Preview a kit, then install it (optional packs with `--with`):

```bash
hunkyard preferences kit install \
  https://github.com/BSH2409/hunkyard-packs.git \
  --kit kits/craft.json --json
hunkyard preferences kit install \
  https://github.com/BSH2409/hunkyard-packs.git \
  --kit kits/full.json --with ruby --with rails --yes --json
```

Or one pack:

```bash
hunkyard preferences pack install \
  'https://github.com/BSH2409/hunkyard-packs.git//packs/tidy' --yes --json
```

Without `--yes`, Hunkyard shows every rule it would add and changes nothing.
Installed packs are copied into your preference store and pinned to the
commit installed.

```bash
hunkyard preferences pack update --json
hunkyard preferences pack mute shared-tidy indent-with-tabs --json
hunkyard preferences pack reach shared-rails --path ~/work --json
hunkyard preferences pack remove shared-go --json
```

`update` previews the changes from this repository; add `--yes` to apply
them. A muted rule stays muted across updates. To add packs that joined an
installed kit, rerun that kit's install command with the optional packs you want.

By default, the session index lists prompt-tier topics. Read the topic for
the task at hand:

```bash
hunkyard preferences pack show planning --topic requirements
hunkyard preferences pack show issue-management --topic triage
hunkyard preferences pack show reliability --topic incident-response
```

The optional push mode uses Hunkyard's existing surface matcher. Use
`pack show` for specific workflow topics when the prompt does not activate
their surface.

## Pack format

```
packs/<name>/
  SKILL.md            what the pack is, and a "## References" list
  pack.json           name, version, digest, title, emoji, status lines
  reference/
    <part>.md         a header saying when the rules load, then the rules
```

A reference file starts with a header:

```
---
surface: formatting
tier: edit
languages: ruby
paths: db/migrate/**
---
```

- `tier`: `core` loads at session start (at most 3 rules per pack), `edit`
  loads when a matching file is edited, and `prompt` is available through
  `pack show` in pull mode or matched to the request in push mode.
- An `edit` topic with both `languages` and `paths` requires both to
  match. Use `languages: all` with specific globs for extensions Hunkyard
  does not recognize. Use `prompt` for framework topics whose filenames
  are shared across stacks.
- Surfaces: `api`, `architecture`, `communication`, `conduct`, `database`,
  `devops`, `errors`, `formatting`, `frontend`, `jobs`, `naming`,
  `performance`, `rails`, `reviews`, `ruby`, `security`, `services`,
  `testing`, `wordpress`.

Each rule is one bullet with a stable key, optionally followed by an example:

```
- [word-arrays] Write an array of only plain words as a `%w` literal.
  prefer: %w[small large]
  avoid: ['small', 'large']
```

The key identifies the rule across versions: rewording a rule keeps its key,
and a key is never reused for a different rule.

## Writing rules

Rules follow Hunkyard's rule-writing convention. The
[rule-writing guide](docs/rule-writing.md) gives it in full, with the research
behind it.

- One imperative sentence, one behaviour, action first: "Use … when …".
- Name a thing before pointing at it: no `that key` ahead of the key.
- Say what to do; a prohibition names its replacement.
- Say where it stops: new code only, a version, or the case it would break.
- Checkable in a diff, a test run or the commands that were run.
- No "always", "never", "must" or hedges; at most 240 characters.
- An example only when the pattern is easier to show than to say, and safe to
  copy as it stands.

Keep a reference file to about 12 bullets, the most important first, and leave
out anything a capable agent never gets wrong.

## Checking a change

`pack.json` holds a digest of the pack's content, so seal a pack after every
edit:

```bash
hunkyard preferences pack seal packs/ruby \
  --name ruby --version 0.2.1 --author hunkyard --json
```

`skipped_invalid` must be 0 and `wording` empty. Bump the version with every
change: patch for rewording, minor for added rules, major for removed or
reversed rules.

## Licence

MIT. See [LICENSE](LICENSE).
