---
surface: architecture
tier: edit
languages: all
paths: *.pl, **/*.pl, *.pm, **/*.pm
---

- [declare-modern-perl] Start new Perl files with `use v5.36` or later to enable strict mode, warnings, and signatures.
- [use-subroutine-signatures] Declare subroutine parameters with signatures instead of unpacking `@_`.
  prefer: sub total($order, $tax_rate) {
  avoid: sub total { my ($order, $tax_rate) = @_;
- [declare-read-only-attributes] Declare Moo attributes `is => 'ro'` with a type constraint unless they change after construction.
- [open-with-three-args] Open files with three-argument `open`, a lexical filehandle, and `autodie`.
  prefer: open my $fh, '<', $path;
  avoid: open FH, $path;
- [end-tests-with-done-testing] End each Test::More file with `done_testing`.
