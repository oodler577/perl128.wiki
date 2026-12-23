# Perl128 0.03

This release aligns the names of all three native Commodore 128 programs.
The direct Perl interpreter, offline POD viewer, TAP runner, CPU usage and
supported Perl subset otherwise remain the same as 0.02.

| Executable | Bytes | Shell command |
|---|---:|---|
| PERL128.PRG | 20,146 | perl |
| PERLDOC128.PRG | 6,096 | perldoc |
| PROVE128.PRG | 20,362 | prove |

The new filenames are canonical, not aliases. The native KERNAL chainloader
loads exactly PERLDOC128.PRG and PROVE128.PRG, verifies startup ABI 3 and
program kind, and reloads PERL128.PRG upon utility completion. All three
programs must come from the same 0.03 release. Do not simply rename
0.02 executables. Old 0.01 and 0.02 release files are unchanged.

## Installation

Download perl128.d71 (1571), perl128.d81 (1581), or the complete
perl128-0.03.zip package. The two disk images contain the matching three
PRGs, POD documentation, ASCII SEQ demonstration and TAP fixtures.
From BASIC in freshly reset native C128 mode:

~~~basic
LOAD"PERL128.PRG",8,1
RUN
~~~

At the prompt, enter:

~~~text
perl demo.pl Brett
perldoc -f print
prove -v basic.t
status
screen 80
~~~

Switch attention to the VDC display when using 80 columns; screen 40
returns to the VIC display. Standalone use is also supported with
LOAD"PERLDOC128.PRG",8,1 or LOAD"PROVE128.PRG",8,1 followed by RUN.

All runtime work remains local. No PETSGI, Meatloaf, Prog8, or host Perl
runtime is needed. See the [Windows setup](https://github.com/oodler577/perl128/wiki/Windows-10-Stock-VICE)
and [native tool documentation](https://github.com/oodler577/perl128/wiki/Native-Perldoc-and-Prove).

## Validation

The three binaries and both disk images were tested with unmodified stock
Linux VICE x128 3.7.1, including 40/80-column execution, standalone utility
launches, repeated chainloading, 1571/1581, bank-1 and optional 256 KiB
REU operation, wrong-version and legacy-name rejection, and error recovery.
See the [validation matrix](https://github.com/oodler577/perl128/wiki/Build-and-Validation)
and SHA256SUMS for the exact tested release.

The suite is a deliberately constrained Perl 5 subset. Physical C128
hardware and Meatloaf remain unverified. Bank 1 and low memory are scratch;
back up the entire REU before opting into the optional driver.

License: same terms as Perl itself (Artistic or GPL-1-or-later); the cc65
runtime retains its included license.

---
[Repository source for this page](https://github.com/oodler577/perl128/blob/main/docs/release-0.03.md) · [Wiki home](Home)
