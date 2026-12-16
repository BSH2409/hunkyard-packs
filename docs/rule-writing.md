# Writing rules agents follow

A pack rule is an instruction a coding agent reads in the middle of its work.
This guide is the convention every rule in this repository follows, and the
published research that informed it. The README and the pack-writer skill
link here instead of restating it.

## The convention

1. **One imperative sentence, one behaviour.** Start with a verb: `Use`,
   `Keep`, `Name`, `Run`, `Write`. Two behaviours are two rules. At most 240
   characters; most fit in 120.
2. **Action first, condition after it.** Write `<Verb> … when <situation>`, not
   `When <situation>, <verb> …`. A rule with no condition applies wherever its
   file or pack applies.
3. **Say what to do.** A prohibition names its replacement: `Use X instead of
   Y`, not `Don't use Y`.
4. **Specific enough to check.** Name the construct, command, file kind or
   value, so a reviewer can check the rule in a diff, a test run or the
   commands that were run.
5. **Plain weight.** No `always`, `never`, `must`, `important` or capitals for
   emphasis; no hedges such as `try to` or `where possible`. When an exception
   is the point, name it: `… unless <case>`.
6. **A reason only when it changes behaviour.** Add `so that …` when the rule
   would otherwise be misapplied or applied too widely.
7. **The domain's own words**, one term per thing across the pack.

An example belongs only to a rule whose pattern is easier to show than to say:
naming, layout, phrasing, a code shape. It is a `prefer` and `avoid` pair, each
side one line of at most 160 characters showing the same thing done both ways.
Hunkyard's privacy filter checks each side, and a rule whose example it rejects
is skipped, so keep URLs, credentials, private names and paths out of
examples.

## A pack file

- Keep a reference file to about 12 rules, the most important first. Author
  order is where delivery starts: grading and specificity can change it later.
- Leave out anything a capable agent never gets wrong, and anything a linter or
  formatter already enforces.
- Scope a file to where it applies, with its languages and paths, so its rules
  arrive with the edits they are about rather than with every prompt.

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

## Checking a rule

`hunkyard preferences pack seal` reports problems it can detect. A pack is
ready when the result shows `skipped_invalid` 0, an empty `wording` list, and
file and rule counts that match what you wrote: an invalid rule is skipped
without failing the seal. The wording checks are pattern heuristics for a
lower-case start, a second sentence, emphasis, hedges and a prohibition with no
replacement; releases after v2.2.4 also flag a rule that opens with its
condition. The rest of the convention is for the reviewer.
