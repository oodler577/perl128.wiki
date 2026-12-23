# Changes

## 0.03 — canonical native utility filenames

- Rename PERLDOC.PRG to PERLDOC128.PRG and PROVE.PRG to PROVE128.PRG.
- Update the native chainloader's PETSCII filenames, derived name lengths
  and startup ABI version (3); reject mixed-version binaries and legacy-only
  filenames cleanly. PERL128.PRG and the in-shell commands are unchanged.
- Rebuild both suite disk formats and the release ZIP; test exact filenames,
  binary extraction, standalone and chainloaded usage, and error recovery.
- No changes to the Perl language, POD or TAP subset.

## 0.02 — native Perl tools and chainloader

- Separate PERLDOC.PRG and PROVE.PRG, standalone or actually chainloaded
  from the interpreter prompt via a native KERNAL controller.
- Versioned bank-0 mailbox preserves arguments, install and source drives,
  40/80 mode and tool exit status across fresh program loads.
- Offline bounded plain POD and function lookup, plus POD-aware source
  evaluation; native explicit-file TAP harness with strict pass/fail checks.
- Both interpreter and prove use the same direct source evaluator, bank-1
  workspace and Z80 source index. REU evaluation stays at 1 MHz.
- Expanded disk packages, fixtures, documentation, Windows stock VICE
  guide and production tool-chain integration tests.

## 0.01 — initial experimental release

- Native C128 direct Perl source interpretation on the 8502, with Z80 line indexing and explicit shared-memory handoff.
- Bank 1 lexical scalar storage using the MMU; optional C1764-compatible REU-backed workspace.
- Native 40-column default and 80-column option, with 2 MHz interpreter execution in 80-column mode.
- Resident Perl-style CLI; bounded scalars, expressions, loops, conditionals and argument access.
- Native KERNAL IEC source loading with configurable device IDs and DOS error checks.
- Distribute `PERL128.PRG`, demo D71/D81 images and release ZIP, with tested hashes.
- Stock VICE correctness and differential transcript tests; physical devices remain unvalidated.
- Comprehensive hardware and language documentation, examples and GitHub wiki.
- Original implementation distributed under Perl's dual Artistic/GPL licensing terms.

---
[Repository source for this page](https://github.com/oodler577/perl128/blob/main/CHANGELOG.md) · [Wiki home](Home)
