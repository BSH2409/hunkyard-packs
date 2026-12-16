# Writing rules agents follow

A pack rule is an instruction a coding agent reads in the middle of its work.
This guide is the convention every rule in this repository follows, and the
published research behind each part of it. Hunkyard checks the parts a program
can check when a pack is sealed; the rest is for the author and the reviewer.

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

An example, as a `prefer` and `avoid` pair of one line each, belongs only to a
rule whose pattern is easier to show than to say: naming, layout, a code shape.

## A pack file

- Keep a reference file to about 12 rules, the most important first. The order
  is the priority when not every rule fits in the agent's context.
- Leave out anything a capable agent never gets wrong.
- Scope a file to where it applies, with its languages and paths, so its rules
  arrive with the edits they are about rather than with every prompt.

## Why

**Lead with the action.** In a study of one policy written in five styles
across coding agents, prescriptive wording was followed more often than
conditional wording: on Claude Code with Claude Opus 5, about 78% against 64%.
Prohibitive wording did worse than prescriptive in two of the four agent and
model pairings ([Do Coding Agents Follow AGENTS.md?](https://arxiv.org/abs/2611.04367)).
A rule that opens with its condition reads as conditional wording; the same
rule with its verb first reads as prescriptive.

**Reasons are optional.** In the same study, explanatory wording, which adds a
reason, was not followed measurably more often than prescriptive wording. A
reason earns its place when it prevents a wrong application, not as
reinforcement.

**Fewer rules, the important ones first.** Adherence falls as instructions
accumulate. In one benchmark, the best models followed 68% of 500 simultaneous
instructions, and models favoured instructions that came earlier
([How Many Instructions Can LLMs Follow at Once?](https://arxiv.org/abs/2507.11538)).
In another, no model followed every rule once there were 80 of them, whatever
the format or placement
([Prompt Design at Scale](https://arxiv.org/abs/2607.19257)).

**Layout matters less than wording.** A factorial study of instruction files
found no detectable effect of file size, instruction position, splitting across
files or contradicting files on adherence
([Instruction Adherence in Coding Agent Configuration Files](https://arxiv.org/abs/2605.10039)).
Time spent on a rule's sentence is better spent than time spent on its layout.

**Deliver rules where they apply.** Short reminders injected at the moment they
are relevant, as user messages, were followed more often than the same
instructions in the system prompt
([Building AI Coding Agents for the Terminal](https://arxiv.org/abs/2603.05344)).
Hunkyard sends edit-time rules with the edit they concern for the same reason.

**Defer to the code when a rule is about style.** When an instruction file and
the existing code disagree, agents followed the file in 90% of convention
choices; one sentence giving the existing code precedence turned that around to
91% following the code
([Stale Instruction Files Override the Code](https://arxiv.org/abs/2610.30571)).
A style rule that should yield to an established codebase says so: `… unless
the surrounding code uses another style`.

**Expect uneven adherence.** Agents follow most explicit instructions in
context files, but some kinds are never respected, and the pattern varies by
kind and by agent
([Do They Do as They Are Told?](https://arxiv.org/abs/2611.13709)). A rule that
matters for safety belongs in a check or a hook as well as in a pack.

## Checking a rule

`hunkyard preferences pack seal` reports in `wording` each rule that does not
start with a capital, holds more than one sentence, uses emphasis or hedges,
or forbids something without naming what to do instead. Releases after
v2.2.4 also report a rule that opens with its condition. A pack is ready when
`wording` is empty; the rest of the convention is for the reviewer.
