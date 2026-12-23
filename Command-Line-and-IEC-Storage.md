# Command line, ASCII and IEC storage

## The resident shell

In native C128 BASIC use `LOAD"PERL128.PRG",8,1` then `RUN`. This loads the linked C128 PRG with a BASIC SYS stub at `$1C01`. It is not a C64-mode PRG or CP/M COM file.

BASIC 7.0's loader does not provide an operating-system argument vector for this launch. The executable establishes a separate `perl128>` command prompt and implements an argv-like resident shell. The command `perl` inside it chooses a local script; it does not launch another PRG, call a desktop server or start a second process.

```text
perl128> perl -e 'print "Hello!\n";'
Hello!
perl128> perl demo.pl Brett
Hello, Brett!
Total = 55
perl128> perl -c demo.pl
demo.pl syntax OK
perl128> perl -w demo.pl Brett
Hello, Brett!
Total = 55
perl128> perl -v
Perl128 0.03
Perl 5 subset for Commodore 128
```

## Interpreter options

```text
perl [-c] [-w] [-e 'code'] [--] [script [arguments ...]]
perl -v
```

| Perl option | Operation |
|---|---|
| `-c` | Parse and validate the whole supported source, without evaluating its statements. Success reports `filename syntax OK`. |
| `-w` | Enable limited uninitialized-value warnings, not full Perl warning behavior |
| `-cw` or `-wc` | Both of the above |
| `-e code` | Evaluate one inline source word; option and code must be separated |
| `--` | Stop flag parsing so a dash-prefixed script/argument can follow |
| `-v` | Report Perl128 version and platform/subset identity |

Switches are case-sensitive and parsed before the script filename or inline arguments. A single `-e` is supported; repeated `-e`, concatenated `-eCODE`, bundled flags beyond `-cw`/`-wc`, `-E`, `-I`, `-M`, `-n`, `-p`, `-d`, `-V` and stdin as a script are unsupported. `-v` returns immediately. Unsupported flags return status 255.

Shell argv is zero-based just as in Perl:

```text
perl128> perl -e 'print $ARGV[0], " ", $ARGV[-1], "\n";' first last
first last
perl128> perl -e 'print scalar @ARGV, ":", $#ARGV, "\n";' A B C
3:2
perl128> perl -e 'print $ARGV[0], "\n";' -- -w
-w
```

## Shell grammar (not Perl syntax)

The prompt groups space/tab-delimited words and strips matching single or double quotes. An opposite quote character inside a quoted word remains part of that word. This is not a UNIX shell; no variable expansion, substitutions, wildcards, pipes, redirection, general backslash escaping, or full quote-escape rules. Backslashes in ordinary input are retained for the Perl string parser. Prefer a source file for complex code.

The command line is at most 160 ASCII characters and 15 words total, including `perl`, the flags and filename/code. There are at most 12 argument pointers; a long/option-heavy invocation may hit the word or byte limit earlier. A too-long typed command is discarded. Unbalanced quotes are rejected. Backspace deletes an entered character. This is a simple line reader, not a full-screen shell editor or interactive Perl REPL.

### Shell-only commands

| Command | Behavior |
|---|---|
| `help` | List invocation and shell controls |
| `screen 40` | Native VIC 40-column display; default |
| `screen 80` | Native VDC 80-column display; bank-1 evaluator requests 2 MHz; REU remains slow |
| `device 8` through `device 11` | Choose default IEC device for subsequent filenames |
| `memory bank1` | Default stock C128 bank-1 scalar workspace |
| `memory reu` | Request REU workspace; first 12 KiB plus destructive driver size probe; fallback if unavailable |
| `perldoc [arguments]` | Chainload PERLDOC128.PRG and return status |
| `prove [arguments]` | Chainload PROVE128.PRG and return status |
| `status` | Print previous command's result byte |
| `quit` | Leave the interpreter and uninstall extended-memory driver |

See [native utilities](Native-Perldoc-and-Prove) for the exact command and TAP/POD subsets. Only these two external PRGs can be dispatched; no general executable loader is exposed in the shell.

The shell has no command history, globbing, current working directory abstraction, external process invocation or shell variable store. `status` is a shell convenience, not a Perl function or a replacement for upstream `$?`.

### Status and diagnostics

| Outcome | Typical stored status |
|---|---:|
| Normal completion or valid `-c` | 0 |
| `exit N;` | N converted to an unsigned byte |
| RUN/STOP detected | 130 |
| Unsupported syntax, option, source read or runtime error | 255 |

Some invalid shell command arguments only print a usage message while leaving status zero. A runtime numeric conversion during `exit` may also expose a status-handling discrepancy. The shell is not a full process environment. There are no independently redirectable STDOUT/STDERR streams.

## Source-file conventions

The default IEC device number is **8**, which is independent of logical file/channel number. A prefix overrides the device for one command:

```text
perl128> perl 8:demo.pl Brett
perl128> perl 9:demo.pl Brett
perl128> perl 10:demo.pl Brett
perl128> device 9
perl128> perl demo.pl Brett
```

The last example uses device 9 until changed. Prefixes `8:`, `9:`, `10:` and `11:` are the recognized device forms. `$0` keeps the original script spelling. They are not Perl switches, and the actual IEC IDs must be configured on the peripherals themselves.

For the stock drive path, save programs as **ASCII text SEQ** files. A D71 image is appropriate for a 1571; D81 for a 1581. Each is supplied in the release with `PERL128.PRG` and `demo.pl`. The PRG is a PRG file, while the source script is a SEQ file with **no load address**, no BASIC tokens, no PETSCII case conversion in the source contents and no Unicode BOM.

The disk reader:

1. Accepts a simple nonempty filename, up to 30 bytes at the parser level (individual drives may impose a 16-character filename limit); rejects commas, wildcard metacharacters and embedded colons.
2. Converts ASCII command filename characters to PETSCII, appends `,S,R`, and opens logical/secondary channel 2 on the chosen device.
3. Reads up to 256 bytes at a time, stopping on short read, EOI or capacity. Source is limited to 8,191 bytes *before* normalization.
4. Closes the file, opens logical/secondary channel 15 for the DOS status, and checks the first two digits. A nonzero DOS status is displayed (e.g. `IEC DOS: 62` for file not found).
5. Converts CR and CRLF to LF, accepts ASCII tab, LF and printable bytes from `$20` through `$7E`, rejects other bytes, and appends a NUL terminator.

Do not treat a colon as a Commodore DOS partition/drive prefix; Perl128 interprets its recognized prefixes as IEC device numbers. Path/URL support, arbitrary DOS command injection, directory navigation, PRG source streams, and general file read/write from Perl are outside 0.03.

### PETSCII versus ASCII

The source parser and token comparisons work in ASCII; the C compiler's char-map pragmas ensure the program's parser literals are also ASCII. The KERNAL keyboard and display stay PETSCII. ASCII lowercase letters are sent as PETSCII `$41–$5A`, uppercase as `$C1–$DA`; newline becomes RETURN (`$0D`). Input translates these alphabet ranges in the reverse direction. The VIC/VDC character set is selected with PETSCII code 14 at mode change.

That conversion applies to the prompt and filenames, **not disk source bytes**. Ensure the character case of the filename matches the file as displayed by the C128 disk directory. On a Commodore screen the backslash code may appear as a pound sign; other punctuation may have graphical glyphs. Use an ASCII-output editor or prepare the SEQ file on a host. The [p8vi editor](https://github.com/p8ug/p8vi) is a particularly useful native authoring option. The project's [C128 quickstart](https://github.com/p8ug/p8vi/blob/main/docs/QUICKSTART.md) documents `p8vi-c128.prg` and `p8vi-c128x.prg` on both 40- and 80-column displays, with the 40/80 DISPLAY key switching them while running. The C128x build keeps its text in bank 1 and accepts the optional `oscii.fnt` font, which gives the missing ASCII punctuation (including braces) recognizable glyphs. Its larger editor buffer does not change the interpreter's 8,191-byte script limit.

To create a new ASCII Perl file in p8vi: `:e demo.pl`, enter the source, `:set ascii`, `:set lf`, then `:wq`. Check that the resulting file is ASCII SEQ data. Quit/save p8vi before loading Perl128: both can use bank 1 as scratch, so do not rely on preserving an editor's unsaved buffer across an interpreter launch. p8vi is a separate Prog8-based application, not a Perl128 runtime or build dependency. See the p8vi documentation for character entry and file-device commands. End-to-end editor-to-interpreter interoperability has not yet been run on physical hardware.

## Physical setup example

| ID | Peripheral | Status |
|---|---|---|
| 8 | Meatloaf | Intended default IEC device; actual firmware interoperability untested |
| 9 | C1571 | Device override supported; source reads verified using VICE's 1571 at 8 |
| 10 | C1581 | Device override supported; source reads verified using VICE's 1581 at 9 |
| 11 | Optional other IEC drive | Address accepted; physical device not validated |

Configure distinct hardware device IDs. The tests use the 1571 at 8 and 1581 at 9; the example configuration above is a proposed physical wiring, not test evidence. Meatloaf needs to return compatible SEQ data and DOS status via native IEC OPEN; an actual Meatloaf fetch has not been demonstrated in this release. No network server is required for Perl128 itself.

See [getting started](Getting-Started) and [hardware architecture](C128-Hardware-Architecture).

---
[Repository source for this page](https://github.com/oodler577/perl128/blob/main/docs/cli.md) · [Wiki home](Home)
