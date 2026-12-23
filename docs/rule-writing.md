# Writing rules agents follow

A pack rule is an instruction a coding agent reads in the middle of its work.
This guide is the convention every rule in this repository follows, and the
research and tests that informed it. The README and the pack-writer skill
link here instead of restating it.

## The convention

1. **One imperative sentence, one behaviour.** Start with a verb: `Use`,
   `Keep`, `Name`, `Run`, `Write`. Two behaviours are two rules. At most 240
   characters; most fit in 120.
2. **Action first, condition after it.** Write `<Verb> … when <situation>`, not
   `When <situation>, <verb> …`. A rule with no condition applies wherever its
   file or pack applies.
3. **Name a thing before pointing at it.** The reader has not reached the
   condition yet, so `that key` or `the entity` ahead of it points at nothing.
   Put the situation into the object instead: `Answer a reused idempotency key
   whose payload differs with a conflict error`, not `Reject reuse of that key
   with a different payload when a write API accepts an idempotency key`.
4. **Say what to do.** A prohibition names its replacement: `Use X instead of
   Y`, not `Don't use Y`.
5. **Specific enough to check.** Name the construct, command, file kind or
   value, so a reviewer can check the rule in a diff, a test run or the
   commands that were run. A threshold is one the reader can decide from the
   code: `when it does not fit on one line`, not `when it is large`.
6. **Say where it stops.** Agents apply a rule as written, to old code as well
   as new. Write `new` when existing code should stay as it is, give the version
   an API needs, and name the common case the rule would break: `… unless a
   framework fixes the signature`.
7. **An action the reader can take.** A rule that asks for a check the agent may
   be unable to run says what to do instead: `… or report it as untested`.
8. **Plain weight.** No `always`, `never`, `must`, `important` or capitals for
   emphasis; no hedges such as `try to` or `where possible`. When an exception
   is the point, name it: `… unless <case>`.
9. **A reason only when it changes behaviour.** Add `so that …` or `because …`
   when the rule would otherwise be misapplied or applied too widely.
10. **The domain's own words**, one term per thing across the pack.

An example belongs only to a rule whose pattern is easier to show than to say:
naming, layout, phrasing, a code shape. It is a `prefer` and `avoid` pair, each
side one line of at most 160 characters showing the same thing done both ways.
The two sides differ only in the rule's point, and the `prefer` side is correct
and safe when copied as it stands, because agents do copy it. Use code on both
sides rather than a description of code.
Hunkyard's privacy filter checks each side, and a rule whose example it rejects
is skipped, so keep URLs, credentials, private names and paths out of
examples.

## A pack file

- Keep a reference file to about 12 rules, the most important first: those an
  agent breaks without being told. Author order is where delivery starts:
  grading and specificity can change it later.
- Leave out anything a capable agent never gets wrong, and anything a linter or
  formatter already enforces.
- Scope a file to where it applies, with its languages and paths, so its rules
  arrive with the edits they are about rather than with every prompt. A rule
  about configuration belongs in a file scoped to the configuration, not to the
  language of the code around it.
- Put everything the agent needs in the rules. `SKILL.md` describes the pack to
  people; the agent never receives it.

## The research behind it

**Wording style.** One study gave coding agents the same policy in four
styles. Prescriptive wording was followed more often than conditional wording:
on Claude Code with Claude Opus 5, about 78% against 64%. Prohibitive wording
trailed prescriptive in two of the four agent and model pairings
([Do Coding Agents Follow AGENTS.md?](https://arxiv.org/abs/2611.04367)). The
study used one wording per style, so it does not isolate clause order; this
repository's action-first convention is a choice informed by it.

**Reasons.** In the same study, the explanatory style, which adds a reason,
changed compliance in different directions for different pairings: it helped
one model and hurt another. A reason is in a rule to prevent a wrong
application, not as reinforcement.

**Number and order of instructions.** On a keyword-inclusion benchmark, the
best models followed 68% of 500 simultaneous instructions, and at moderate
counts they favoured instructions that came earlier
([How Many Instructions Can LLMs Follow at Once?](https://arxiv.org/abs/2507.11538)).
On an essay benchmark, fully compliant answers were rare at 80 rules and
absent at 120, whatever the format or placement
([Prompt Design at Scale](https://arxiv.org/abs/2607.19257)). Packs keep
files short and put the important rules first.

**File layout.** A factorial study of instruction files found no detectable
effect of file size, instruction position, splitting across files or a
contradicting file on adherence to one annotation task, under the conditions it
tested
([Instruction Adherence in Coding Agent Configuration Files](https://arxiv.org/abs/2605.10039)).

**Timing.** In one terminal coding agent, short reminders of existing
instructions injected as user messages when they became relevant were followed
more often than the same reminders sent with the system role
([Building AI Coding Agents for the Terminal](https://arxiv.org/abs/2603.05344)).
Hunkyard's edit-time delivery, which sends a file's rules with the edit they
concern, is a separate design choice in the same spirit.

**Existing code.** In constructed Python projects whose instruction file and
code disagreed, agents followed the file in 90% of convention choices; one
sentence in the user-level instruction file giving the existing code
precedence turned that to 91% following the code
([Stale Instruction Files Override the Code](https://arxiv.org/abs/2610.30571)).
This repository's convention for a style rule that should yield to an
established codebase is to name the exception: `… unless the surrounding code
uses another style`.

**Uneven adherence.** In a study of real context files and the commits agents
made under them, agents followed most measurable instructions, but 37.3% of
the evaluated instructions were followed in none of the applicable commits
examined
([Do They Do as They Are Told?](https://arxiv.org/abs/2611.13709)). A rule
that matters for safety belongs in a check or a hook as well as in a pack.

## What testing these packs showed

In December 2026 the packs were tested on Claude Sonnet 5.6, Claude Opus 5.6
and GPT-6.2 Sol in Codex, all at medium effort. The runs were single answers
without tools, mostly one per task and model, graded by Sonnet, so small
differences are noise.

- **Agents follow the rules they are given.** Over 101 tasks, work followed
  about 84% of the applicable rules with no rules in context and about 98% with
  them. Codex completed about 85 of the 101 tasks in the first two arms.
- **Clause order matters little.** The older condition-first wording reached
  98.1% against 98.6% for action first.
- **Most rules describe what agents already do.** No model broke 732 of the 978
  rules that came up when it had not seen them. One task per rule is weak
  evidence for removing a rule, and good evidence for not putting it first.
- **Rules without a limit cause unrequested changes.** On ten one-line fixes in
  existing files, changes nobody asked for, comment edits aside, rose from 0.02
  to 0.62 per fix with the packs loaded. After the first round of rewording the
  figure was 0.15.
- **Rules that ask for an impossible check stay broken.** Most rules broken by
  all three models while in context asked for a browser, a screen reader or a
  test run the agent did not have.
- **Readers stumble on forward references.** Asked to flag problems, Sonnet and
  Opus agreed on 42 unclear rules before the rewording and 10 after its first
  round. A second round was checked on Sonnet and Opus with the small fixes and
  the reader test only.

## Checking a rule

`hunkyard preferences pack seal` reports problems it can detect. A pack is
ready when the result shows `skipped_invalid` 0, an empty `wording` list, and
file and rule counts that match what you wrote: an invalid rule is skipped
without failing the seal. The wording checks are pattern heuristics for a
lower-case start, a second sentence, emphasis, hedges and a prohibition with no
replacement; releases after v2.2.4 also flag a rule that opens with its
condition. The rest of the convention is for the reviewer.
