# Perl128 0.02

Native direct Perl 5 subset interpreter for the stock Commodore 128 —
now with actual on-machine Perl tool chaining.

## New in 0.02

- PERLDOC.PRG: offline POD viewer, local guide, function lookup, embedded
  documentation.
- PROVE.PRG: explicit-file plain TAP runner, including -v and multiple
  sources. It uses the same 8502 evaluator and Z80 line index as Perl128.
- Both utilities run independently from BASIC or can be chainloaded by
  perldoc/prove at the Perl128 prompt. The low-memory controller uses
  native KERNAL LOAD, not a built-in imitation, preserving display mode,
  command text, installation/source IEC drives, and status.
- The interpreter skips embedded POD without compiling or rewriting source.
- Optional 256 KiB REU-backed evaluation stays at 1 MHz in either screen
  mode; after utility chaining Perl128 resumes with bank 1.

## Downloads

- PERL128.PRG, PERLDOC.PRG, PROVE.PRG — the three native executables.
- perl128.d71 — 1571 suite disk; perl128.d81 — 1581 suite disk.
  Both contain all three PRGs, ASCII SEQ demo, manuals, positive and
  intentional negative TAP fixtures.
- perl128-0.02.zip — binaries, source, build/test scripts, docs and license.
- SHA256SUMS — verify exact downloads.

For a clean native-mode C128, attach the suite disk on device 8:

~~~basic
LOAD"PERL128.PRG",8,1
RUN
~~~

At the prompt type:

~~~text
perl demo.pl Brett
perldoc -f print
prove -v basic.t
status
screen 80
~~~

View the VDC screen after switching. Type screen 40 to return to VIC,
and quit to return to BASIC. See the [Windows 10 stock VICE setup](https://github.com/oodler577/perl128/wiki/Windows-10-Stock-VICE).

## Verification and limits

The DC VM build was tested with unmodified stock Linux VICE x128 3.7.1,
true-drive 1571 and 1581 emulation, VIC 40 and VDC 80 columns, including
no REU and optional 256 KiB REU. Original interpreter differential tests,
production PRG keyboard/screen tests, standalone and repeated chain
round trips, separate install/source drives, TAP pass/fail/error fixtures
and missing/wrong program recovery are documented in the
[validation reference](https://github.com/oodler577/perl128/wiki/Build-and-Validation).

This is a deliberately bounded strict Perl 5 subset, not all Perl,
Test::More or all TAP. Physical devices and Windows itself were not
tested. The suite requires a freshly reset C128 in native mode; bank 1
and low workspace are scratch. Opt-in REU capacity probing may overwrite
data beyond the first 12 KiB: back up the entire REU first.

[Source repository](https://github.com/oodler577/perl128) ·
[Wiki with hardware, language and utilities guides](https://github.com/oodler577/perl128/wiki).
Original project code is available on Perl's Artistic-or-GPL terms;
cc65 runtime attribution remains included.

---
[Repository source for this page](https://github.com/oodler577/perl128/blob/main/docs/release-0.02.md) · [Wiki home](Home)
