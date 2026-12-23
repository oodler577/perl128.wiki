# Native perldoc, prove and chainloader (0.03)

All three executables are native C128 programs. No network, Meatloaf,
Prog8, host Perl runtime, or bytecode is required. The installed PRGs
and the bundled POD/SEQ files should stay together on one IEC disk.

| Executable | Shell command | Purpose |
|---|---|---|
| PERL128.PRG | perl | Direct source interpreter and launcher |
| PERLDOC128.PRG | perldoc | Local POD viewer, no interpreter linked |
| PROVE128.PRG | prove | TAP harness linked with the same interpreter |

Use the usual Perl128 prompt:

    perldoc perl128
    perldoc -f print
    perldoc -t 8:demo.pl
    prove basic.t
    prove -v 8:basic.t 9:args.t
    status

The last command reports the returned utility status. No PRG filename
needs to be typed in the shell. Alternatively, at BASIC, load
PERLDOC128.PRG or PROVE128.PRG from the disk using LOAD with secondary
address 1, then RUN. At the utility prompt, type the arguments, with
or without the utility's name. Both standalone programs accept
screen 40, screen 80, device 8 through device 11, status, help and quit.

## perldoc

    perldoc [-t] [-f] [--] topic

- A bare topic maps to a local topic.pod on the suite's **install drive**.
  The supplied perl128.pod describes the native environment.
- The -f flag searches exact =head2 headings in the bundled perlfunc.pod;
  the supplied entries cover print, defined, scalar and exit.
- An explicit filename or IEC-prefixed filename uses the selected source
  drive or the specified device. For example, perldoc 9:demo.pl.
- All output is plain text (so -t is accepted but redundant). Headings,
  paragraphs, verbatim lines and =item labels are shown. =over/=back
  are layout markers only. Simple B<...>, I<...>, C<...>, F<...> and
  L<...> sequences display their contents; there is no rich-text
  formatting, nested markup, link resolution, index, or interactive pager.
  Long documents scroll through the native screen editor.
- Only bounded ASCII (8,191 bytes) is supported; cannot fetch upstream
  manuals, download modules, process arbitrary Pod extensions, or render
  HTML. No matching text is status 1; bad options or IEC errors are 255.

The interpreter itself skips column-one POD commands introduced by an
equals sign followed by an ASCII letter, through the next matching
=cut directive or end of source, in both passes. A =cut line terminates
an existing POD section; keep normal upstream POD paragraph formatting.
Line offsets include the skipped documentation. The demo contains POD
between executable statements; the same demo runs under upstream Perl.

## prove

    prove [-v] [--] test.t [test.t ...]

This is a small native implementation of the existing prove command's
explicit-file use case. Test scripts use ordinary supported Perl and
print TAP; they do not require a C128-specific assertion API. For example:

~~~perl
use strict;
use warnings;
print "1..2\n";
if (1 + 1 == 2) { print "ok 1 - arithmetic\n"; }
else { print "not ok 1 - arithmetic\n"; }
if ("A" eq "A") { print "ok 2 - strings\n"; }
else { print "not ok 2 - strings\n"; }
~~~

Each file is separately loaded, source-validated and evaluated with
empty @ARGV and fresh lexical state. Output is consumed as ASCII at the
interpreter's output boundary; no intermediate TAP file is necessary.
-v additionally prints every emitted line. The summary reports each
file's result and the overall file count. 0 = all passed; 1 = any failed
(including source/IEC errors); 255 = invalid command syntax.

Supported TAP:

- Optional first TAP version 13 line; blank lines and column-one
  comments beginning with #.
- Exactly one plan 1..N (1 to 32,767), preceding all results or following
  them; no results after a trailing plan.
- ok / not ok, optional sequential result number, optional description.
  Numbering, count, plan and nonzero interpreter status are checked.
- Lines up to 160 ASCII bytes; final line need not end in LF.
- Malformed TAP, missing/duplicate plan, excessive/short result count,
  out-of-order numbering, bailout, interpreter failure and assertion
  failures are failures. All directives, including SKIP and TODO, are
  rejected rather than falsely reported as success.

Not implemented: Test::More, test modules, skip-all plans, TODO/SKIP,
subtests, YAML, parallel tests, recursive discovery, wildcards, harness
environment variables, arbitrary Perl switches, and subprocesses.
The included basic.t, args.t and version.t are positive fixtures;
other .t files on the disks intentionally exercise failure paths.
Explicitly name the tests you want to run.

## Actual native chainloading

All PRGs start at bank 0 $1C01 with the BASIC bootstrap SYS 7181
($1C0D). The startup adds a JMP and a six-byte signature at $1C10:
ASCII P128, ABI byte 3, kind byte (0 interpreter, 1 perldoc, 2 prove).

| Region (bank 0) | Use |
|---|---|
| $1300-$15FF | Reserved controller region (768 bytes); assembled controller uses only a portion |
| $1600-$16AD | 174-byte mailbox: magic, state, active bit, baseline hardware SP, program kind, install/source devices, screen, status, REU preference and 161-byte raw command |
| $1C01 onward | The currently loaded PRG; shared application image area |

As of 0.03, the controller requests PERLDOC128.PRG and PROVE128.PRG by their exact canonical PETSCII filenames (14 and 12 characters, respectively), rather than the 0.02 filenames. These lengths fit the Commodore DOS 16-character filename limit. The startup signature is now version 3 to reject accidental mixed-version installations; the mailbox layout and commands are unchanged. Install the complete matching 0.03 suite, not renamed 0.02 binaries. No legacy-filename fallback is provided.

The controller runs outside the overwritten program region. On dispatch,
Perl128 copies the tiny linked controller to $1300, retains the original
un-tokenized command in the mailbox, records state and requests a clean
runtime exit. A modified cc65 C128 startup runs destructors, restores the
BASIC zero page, MMU and hardware stack, then jumps to the low controller.
The controller records the original hardware SP, sets filename and load
bank to 0 with C128 SETBNK, and uses KERNAL SETNAM/SETLFS/LOAD for the
actual utility PRG. It verifies the fixed entry signature, ABI and expected
kind, calls $1C0D, and the utility consumes the mailbox and runs one command.
The utility RTS returns to the controller, which loads and verifies
PERL128.PRG, re-enters its startup, restores the selected display and
source device and reports the returned status. On subsequent dispatches
the controller resets to the original BASIC hardware SP instead of growing
the call stack. On quit, the restored interpreter returns through the
controller to BASIC. Missing, wrong-kind or wrong-ABI utilities report 255 and attempt
to reload Perl128. If reloading Perl128 fails, the controller goes back to
BASIC. The fixed signature catches mistakes in suite versions/kinds, not
arbitrary malformed or malicious PRG load addresses; use trusted media.

The program's boot device (from the KERNAL device byte, falling back to 8)
is separate from the mutable default source IEC device. During chaining
all executables and named POD topics are located on the install drive.
Keep that disk attached while switching source drives. The screen mode is
preserved, and tool status is queryable immediately after return. Bank 1
is scratch; a new interpreter has no previous lexical variables. To avoid
repeated destructive REU capacity probes, return always uses bank 1 and
notifies the user if REU was previously selected. An opt-in REU interpreter
runs at 1 MHz even in 80-column mode; bank-1 evaluation still uses 2 MHz
in 80 columns.

The low-memory workspace is not saved/restored for other applications.
Use a freshly reset native C128; no concurrent program, arbitrary memory
configuration, or resident BASIC extension is supported. See
[hardware architecture](C128-Hardware-Architecture) and [testing](Build-and-Validation).

---
[Repository source for this page](https://github.com/oodler577/perl128/blob/main/docs/tools.md) · [Wiki home](Home)
