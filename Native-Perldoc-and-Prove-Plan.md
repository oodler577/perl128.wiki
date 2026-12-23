# Native perldoc and prove: historical 0.01 proposal

**Historical design proposal for 0.01.** The current implementation (including the utility renames in 0.03) is documented in [Native perldoc and prove](Native-Perldoc-and-Prove). The two utilities should be standalone C128 programs that can also be invoked by name from inside the Perl128 resident shell. Both remain entirely local and run in native C128 mode.

## Executables and invocation

| Program | Responsibility |
|---|---|
| `PERL128.PRG` | Perl interpreter and resident command launcher |
| `PERLDOC.PRG` | Native, offline POD documentation viewer |
| `PROVE.PRG` | Native runner for Perl tests that emit TAP |

The intended shell UX matches familiar Perl tools, within the supported subset:

```text
perl128> perldoc perl128
perl128> perldoc -f print
perl128> prove 8:basic.t
perl128> prove -v 8:basic.t 9:args.t
```

Rather than embed the whole help/TAP tool implementation in Perl128, these commands would dispatch to `PERLDOC.PRG` and `PROVE.PRG`. Each program would also work when loaded directly from BASIC, with a small utility-specific command prompt for arguments. PRG files are independent native programs; no Prog8, interpreter server or shell emulation on another computer is required.

### Native launcher / return path

The current linked programs begin at `$1C01` with a BASIC startup stub and share the standard cc65 bank-0 program region. A usual `JSR` into the PRG is unsafe: loading a second standard PRG overwrites the first program, including the runtime, not merely its user data. A targeted native chainloader can accommodate this without reserving large portions of bank 0 for duplicate applications.

```mermaid
sequenceDiagram
    participant P as Perl128 prompt
    participant L as Low-memory launcher
    participant I as Native utility PRG
    P->>L: Command, argv, config
    P->>L: Clean runtime exit
    L->>I: KERNAL LOAD and start
    I->>L: Return utility status
    L->>P: Reload interpreter and restore prompt
```

A loader and small, versioned mailbox in a verified region below the PRG load range (candidate: bank 0 `$1300–$17FF`; see the [C128 Programmer's Reference Guide](https://www.pagetable.com/docs/Commodore%20128%20Programmer%27s%20Reference%20Guide.pdf#page=214)) would carry the bounded command line, install-device ID, source-device selection, screen mode, return request and status. The exact addresses must be validated against the real KERNAL, screen, assembly and cc65 memory maps. Preserve the original BASIC return path and runtime cleanup, not the overwritten C stack. The launcher should be able to reload Perl128 even after a utility failure and return to BASIC safely when an executable cannot be loaded.

Keep the device from which the executables were installed separate from the current IEC source-file device: selecting `device 9` for tests must not accidentally make the loader assume `PROVE.PRG` is on that disk. Save and restore the selected 40/80 display, drive, and last status; restore other settings only if safe. An invocation runs in a separate program image and returns to a fresh interpreter prompt (0.01 has no persistent lexical variables across interpreter invocations anyway). Standalone utilities do not need to reload Perl128.

Test repeated round trips, missing utility/main PRG, wrong bootstrap signature, bad argv, STOP/quit, both display modes, and restoration after failures. Document any RAM reservation and incompatible application state.

## perldoc

Standard native command forms proposed:

- `perldoc perl128` — bundled POD guide on disk.
- `perldoc -f print` — look up supported functions in local documentation such as `perlfunc.pod`.
- `perldoc 8:demo.pl` — read POD embedded in a script; `-t` plain output.
- Optional bounded formatting, pagination/scrolling for 40- and 80-column displays.

Store actual POD (Plain Old Documentation) files on ordinary IEC media. Only support a documented POD subset initially: headings, paragraphs, verbatim paragraphs, `=over`/`=item`/`=back`, `=cut`, and basic inline formatting. The interpreter will need to skip the corresponding POD regions in executable source, as upstream Perl does. The docs should describe only features supported by the real runtime. No remote perldoc service, HTML engine, CPAN downloader, or novel Perl grammar.

Use a tiny native viewer, shared IEC reader and screen utilities. Keep the large interpreter core out of the standalone viewer.

## prove

Support a bounded subset of the existing Perl prove utility: explicit test files, `-v`, and `--`. Native loading by IEC device/filename. Reuse exactly the Perl128 evaluator source in PROVE.PRG rather than creating a second Perl parser or depending on an upstream Perl executable. Run each file independently with the same source validation, banked values, Z80 indexing and execution status semantics as normal Perl128.

Tests can initially produce real TAP (Test Anything Protocol) without a Test::More module:

```perl
use strict;
use warnings;
print "1..2\n";
if (1 + 1 == 2) {
    print "ok 1 - arithmetic\n";
}
else {
    print "not ok 1 - arithmetic\n";
}
if ("A" eq "A") {
    print "ok 2 - string comparison\n";
}
else {
    print "not ok 2 - string comparison\n";
}
```

Such a .t file is valid ordinary Perl and can be run with desktop `prove` as well. The target runner needs to account for plan, result numbering, diagnostics, missing/extra results, failures, invalid TAP and interpreter errors/exit status; a failing assertion cannot be silently reported as success. Design and document the supported TAP subset (especially skip/TODO and bailout semantics) before adding broader harness options. `use Test::More` is not available in Perl128 0.01 and should not be advertised before compatible module/builtin semantics are implemented and tested.

Use a small streaming TAP consumer associated with the interpreter's ASCII output boundary. Ordinary screen output can still be displayed in verbose mode. Summary status must be returned through the launcher, not inferred from a return to the prompt. No shell subprocess or network connection is needed.

## Acceptance gates

1. Both independently loadable native PRGs run on a stock C128 in VICE without an REU.
2. Perl128 shell dispatch launches the corresponding file, passes quoted arguments, and restores the interpreter prompt/status.
3. POD rendering works from media in both display modes; POD in executable source is ignored correctly.
4. A positive TAP test passes with both desktop prove and native PROVE.PRG; failing, malformed and truncated TAP fixtures fail. Multiple specified test files, missing files, interpreter errors and nonzero exits are covered.
5. Test IEC 1571/1581 emulation and device prefixes in the launcher; do not claim actual Meatloaf or physical hardware until validated.
6. Keep the prior 0.01 release immutable; issue a later release only after acceptance gates and an updated language/tool reference.

This is the preferred architecture, not shipping code. Actual addresses, sizes, loader/CRT startup integration, parser changes, TAP coverage and native physical behavior remain to be developed.

---
[Repository source for this page](https://github.com/oodler577/perl128/blob/main/docs/tools-plan.md) · [Wiki home](Home)
