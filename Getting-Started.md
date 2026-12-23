# Getting started with Perl128 0.03

## Choose an artifact

From the [release](https://github.com/oodler577/perl128/releases/tag/v0.03):

| File | Use |
|---|---|
| `PERLDOC128.PRG` and `PROVE128.PRG` | Standalone native utilities, also called from Perl128 |
| `PERL128.PRG` | Copy to an IEC peripheral as a native C128 PRG |
| `perl128.d71` | 1571 demonstration disk, including all three PRGs, POD manuals and ASCII SEQ demos/tests |
| `perl128.d81` | 1581 demonstration disk with the same contents |
| `perl128-0.03.zip` | All binaries, source, test and build scripts, documentation, licenses and checksums |
| `SHA256SUMS` | Check release download integrity |

**Upgrading from 0.02:** install all three 0.03 executables (or use the new disk image). Merely renaming the old utilities is not sufficient; the new chainloader also requires the 0.03 startup signature. The ordinary `perldoc` and `prove` commands are unchanged.

Use a stock C128/128D in **native 128 mode** (not C64 mode or CP/M). Reset before running, close/backup any important BASIC or REU data, and use appropriate video output for the selected screen. Do not press RESTORE during the Z80 handoff.

1. Put all three PRGs and the supplied ASCII SEQ source/POD/test files on your chosen peripheral, or attach one of the disk images.
2. Start the C128 and use the PRG's actual device ID. For device 8:

   ```basic
   LOAD"PERL128.PRG",8,1
   RUN
   ```

3. Enter commands at `perl128>`. It starts in 40 columns, in the bank-1 memory mode, default IEC source device matching the boot device (normally 8).

   ```text
   Bank 1 workspace
   Perl128 0.03
   Type help for commands.
   perl128> perl demo.pl Brett
   Hello, Brett!
   Total = 55
   perl128> perl demo.pl
   Hello, World!
   Total = 55
   ```

4. Try `perl -c demo.pl`, `perl -v`, `help`, `status`, and `screen 80` (view the VDC display). `screen 40` returns to VIC output.
5. Try `perldoc -f print`, `perldoc perl128` and `prove -v basic.t`. See [native utilities](Native-Perldoc-and-Prove).
6. `quit` returns from the resident program.

The prompt accepts familiar Perl command arguments and a bounded Perl 5 subset. Read [the subset reference](Perl-Language-Subset) before preparing larger scripts. It is a source interpreter rather than a Perl REPL, a standard C128 BASIC command, or a full UNIX shell.

## First program

Save as ASCII SEQ `hello.pl` on a drive:

```perl
use strict;
use warnings;
my $name = $ARGV[0];
if (!defined $name) {
    $name = "World";
}
print "Hello, $name!\n";
```

`perl hello.pl Brett` prints `Hello, Brett!`. `perl 9:hello.pl Brett` requests device 9 for this invocation. `perl -e 'print "Hello!\n";'` does not need a disk script.

## Native source editing with p8vi

Use [p8vi](https://github.com/p8ug/p8vi) (see [downloads](https://github.com/p8ug/p8vi/releases) and [upstream quickstart](https://github.com/p8ug/p8vi/blob/main/docs/QUICKSTART.md)). Its native C128 and C128x builds follow the 40/80 DISPLAY key and support either screen. The C128x build uses bank-1 text storage and can use `oscii.fnt` for recognizable ASCII punctuation. Save Perl program files as ASCII using `:set ascii` and `:set lf`, then `:wq`. Quit and save the editor before launching Perl128; its bank-1 workspace is not an editor-preservation mechanism. This independent editor is optional and does not introduce a Prog8 dependency into Perl128.

## Emulated setup

For Windows 10, see the [stock VICE Windows walkthrough](Windows-10-Stock-VICE).

A user with legally supplied compatible C128 and drive ROMs can boot the release disk image using stock VICE:

```sh
x128 -drive8type 1571 -drive8truedrive -8 perl128.d71 \
  -autostart perl128.d71:PERL128.PRG
```

For the D81 image, select drive type 1581 and substitute `perl128.d81` in the two image arguments. Attach a second drive using an appropriate device ID and image if desired. Use VICE's normal keyboard/paste facilities to enter text and its 80-column window for the VDC. No custom emulator or networking overlay is required.

## Optional C1764

At the prompt, `memory reu` opts into the REU extended-memory driver. It does **not** expand the 8,191-byte source or 48-scalar language limits yet. It changes where the scalar records are stored. It overwrites the first 12 KiB and the cc65 driver's capacity probe can write elsewhere in REU memory; back up the entire REU. The interpreter now stays at 1 MHz with REU selected even when the VDC is active; physical DMA timing remains unverified. `memory bank1` returns to stock bank-1 storage. With no REU detected, the interpreter tries to fall back to bank 1.

## Troubleshooting

| Symptom | Check |
|---|---|
| BASIC error rather than resident prompt | Native C128 mode; loaded the actual `PERL128.PRG` as PRG using `,1`, then RUN |
| Blank screen after switching | Inspect the other video output/window; `screen 40`/`screen 80` choose different hardware displays |
| `IEC DOS: 62` | Device ID, filename case, actual SEQ file type; check disk directory |
| `Source must be ASCII text` | Not PETSCII-converted or BASIC-tokenized; LF/CRLF/CR accepted; remove BOM and unsupported bytes |
| Unsupported scalar/statement/expression | Verify admitted syntax and declaration, or test with `perl -c filename` |
| String/number/source/nesting limit | Reduce program/value to supported bounds |
| REU unavailable | Continue in stock bank-1 mode |
| Infinite loop | Try physical RUN/STOP; emulator tests do not establish real-machine STOP timing. Do not rely on RESTORE during handoff. |

The intended physical configuration is Meatloaf at 8, 1571/1581 on unique other IDs. These exact physical devices remain to be tested; see [command-line and storage](Command-Line-and-IEC-Storage).

---
[Repository source for this page](https://github.com/oodler577/perl128/blob/main/docs/getting-started.md) · [Wiki home](Home)
