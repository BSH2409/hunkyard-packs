---
surface: architecture
tier: edit
languages: all
paths: *.pl, **/*.pl, *.pm, **/*.pm, *.t, **/*.t
---

- [declare-modern-perl] Start new Perl files with `use v5.36`, or the newest version the project supports, for strict mode, warnings and signatures.
- [use-subroutine-signatures] Declare subroutine parameters with signatures instead of unpacking `@_` in files that enable signatures.
  prefer: sub total($order, $tax_rate) {
  avoid: sub total { my ($order, $tax_rate) = @_;
- [open-with-three-args] Open files with three-argument `open` and a lexical filehandle, with `autodie` or a check of the result.
  prefer: open my $fh, '<', $path or die "open $path: $!";
  avoid: open FH, $path;
- [declare-read-only-attributes] Declare Moo attributes with a type constraint, and with `is => 'ro'` unless they change after construction.
- [end-tests-with-done-testing] End each Test::More file with `done_testing`.
