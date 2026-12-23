---
surface: security
tier: edit
languages: all
paths: *.pl, **/*.pl, *.pm, **/*.pm
---

- [untaint-with-allowlist-patterns] Untaint input with a regex that captures only the expected characters.
  prefer: my ($id) = $input =~ /\A(\d+)\z/;
  avoid: my ($id) = $input =~ /(.*)/s;
- [enable-taint-on-web-scripts] Run new web-facing scripts in taint mode, and set `$ENV{PATH}` to fixed directories before running an external command.
- [run-commands-in-list-form] Run external commands with list-form `system` or `IPC::Run3` instead of a single shell string or interpolated backticks.
  prefer: system('git', 'log', $ref)
  avoid: system("git log $ref")
