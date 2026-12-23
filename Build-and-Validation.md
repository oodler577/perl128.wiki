# Build, testing and validation — 0.03

## Reproduce a binary

On a Unix-like development host install GNU make and cc65 (cl65, ca65, ld65). On Ubuntu 24.04, the packages used for the measured release are cc65 `2.19-1` (cl65 reports V2.18), VICE `3.7.1+dfsg1-2build3` (x128 and c1541 3.7.1), plus Python 3, Perl 5, Xvfb and core utilities. VICE may require enabling the Ubuntu multiverse repository.

```sh
git clone https://github.com/oodler577/perl128.git
cd perl128
git checkout v0.03
make
make disk
sha256sum -c release/0.03.sha256
```

`make disk` builds/uses the PRG then writes all three PRGs, POD guides, the ASCII example and TAP fixtures to D71 and D81 images using c1541. The test scripts create temporary test images separately. The release job uses the same Ubuntu 24.04 toolchain and refuses to publish if its PRG/disk hashes do not match the tested snapshot.

| Artifact | Bytes |
|---|---:|
| `build/PERL128.PRG` | 20,146 |
| `build/PERLDOC128.PRG` | 6,096 |
| `build/PROVE128.PRG` | 20,362 |
| `build/perl128.d71` | 349,696 |
| `build/perl128.d81` | 819,200 |

[Expected exact hashes](https://github.com/oodler577/perl128/blob/main/release/0.03.sha256) are generated from the tested snapshot and verified by a clean recompile and repeat disk build. Different toolchain/library versions or linker layouts can change the hash. The package ZIP is a convenience distribution; GitHub provides source archives for the tagged commit.

## Run stock VICE integration tests

Testing needs compatible C128 and disk-drive ROM data. ROMs are not distributed or committed. Point x128 to an appropriate lawfully supplied ROM data directory. Some packaged VICE builds lack ROMs or expect different character-ROM filenames; supply matching data for your version, without modifying the emulator binary. The test setup used the stock international C128 ROM and a local compatibility filename alias for an unused alternate character ROM.

```sh
export VICE_ROM_PATH=/path/to/vice/data
make test
make test-shell
make test-tools
```

`make test` builds `build/TEST.PRG` using `-D AUTOMATED`; the harness supplies command strings to the same parser/CLI/IEC/processor bridge used by the production program. It formats D71/D81 test disks, uses true-drive 1571 at device 8 and 1581 at device 9, and runs two configurations (REU off and 256 KiB REU on). A cycle limit terminates the emulator after the native test reaches its done marker. The harness writes an ASCII transcript as a SEQ file. c1541 extracts the transcript, and `tests/check.py` checks completion, status, line counts and output against ordinary host Perl for admitted invocations. The assertions also check explicit native rejection/error paths.

`make test-shell` separately boots the real `PERL128.PRG` on a demonstration D71 and sends actual command input via the stock VICE local monitor. It reads the screen editor mode byte at `$D7` (00 for 40, 80 for 80) and inspects the actual VIC and VDC screen RAM for the greeting and total. The monitor listens only on loopback, and is a test instrument, not a runtime requirement.

The release-name test extracts the three PRGs from both disk images, checks their canonical names and absence of the old utility filenames, compares every extracted byte with the production binary, and validates all startup signatures and program kinds. The production tool tests boot real PRG images with true-drive 1571 and
1581 emulation, type real keyboard commands, read the native display RAM
and inspect the low-memory mailbox. They verify the status, mode and
actual prompt after each chain round trip or standalone command. There is
no resident host service. The only host involvement is the emulator and
test automation. Test sources are ordinary ASCII files.

## Recorded evidence

Release preparation, version 0.03:

| Environment | Observed result |
|---|---|
| Stock x128 3.7.1, standard 128 KiB C128, no REU | 24/24 native commands; 17 host Perl comparisons |
| Stock x128 3.7.1, same machine with 256 KiB REU | 24/24 native commands; 17 host Perl comparisons |
| Production `PERL128.PRG` with keyboard input | PASS; greeting and `Total = 55` in both VIC and VDC screen RAM |
| 1571 emulated true drive, IEC 8 | PASS; ASCII source, multi-block source and error-line indexing |
| 1581 emulated true drive, IEC 9 | PASS; source read and missing-file DOS error |
| Explicit REU request, REU absent | PASS; bank-1 fallback |
| Explicit REU request, 256 KiB REU detected | PASS; value storage and output |
| PERLDOC and PROVE standalone (each screen mode) | PASS |
| Repeated interpreter-to-utility-to-interpreter disk chain with quoted args | PASS, both screen modes |
| POD headings, function lookup, embedded docs, no match/bad option | PASS, both screen modes |
| Positive TAP (plan first and last, version/comment lines, unnumbered/numbered), multiple files | PASS |
| False assertion, short/extra count, numbering, bailout, duplicate and absent plans, trailing plan, unsupported directives, excessive plan, syntax or runtime exit, missing file | Rejected; status 1 |
| Source device 9 while PRGs on 8, and suite boot from 9 | PASS |
| Canonical names and ABI 3 in both D71/D81 images | PASS; extracted PRGs byte-identical |
| Old utility filenames alone, wrong ABI under canonical name | Rejected; status 255, interpreter reloaded |
| Missing utility, wrong-kind utility, interpreter missing after utility | PASS; recover interpreter or return BASIC |
| 256 KiB REU in 80 columns, chain resets to bank 1 | PASS (emulator only) |
| Real C128/C1764/REU Grande/Meatloaf/physical 1571 and 1581 | NOT TESTED |

Host Perl reference: v5.38.2. A comparison counts a specific supported command, comparing output + status. 17 comparisons per configuration = 34 observations of the same 17 case shapes across two configurations. The remaining seven commands per run check native-specific failures or shell memory/display controls. These numbers are not a count of distinct Perl features or a language-wide compliance figure.

[Native transcript without REU](https://github.com/oodler577/perl128/blob/main/docs/evidence/0.03-no-reu.txt) · [Native transcript with REU](https://github.com/oodler577/perl128/blob/main/docs/evidence/0.03-256k-reu.txt) · [Production screen smoke-test evidence](https://github.com/oodler577/perl128/blob/main/docs/evidence/0.03-shell.txt) · [Production chain and standalone evidence](https://github.com/oodler577/perl128/blob/main/docs/evidence/0.03-tools.txt) · [Recovery and drive tests](https://github.com/oodler577/perl128/blob/main/docs/evidence/0.03-tools-errors.txt) · [Desktop prove reference](https://github.com/oodler577/perl128/blob/main/docs/evidence/0.03-host-prove.txt) · [Canonical release filename checks](https://github.com/oodler577/perl128/blob/main/docs/evidence/0.03-names.txt).

Desktop prove passed all three positive fixtures (5 assertions).
The chain tests intentionally invoke failing fixtures one at a time and
assert the nonzero mailbox status rather than only matching a printed
summary. Test coverage is finite; it is not a general upstream Perl or
TAP compliance claim. The earlier 0.01 and 0.02 transcripts remain in this repo
and those releases are unchanged.

### What the suite checks

- Inline source and normal disk source.
- Argument indexing/count/list, undef/defined, lexical shadowing, scalar interpolation, unary plus and expression precedence.
- C-style for and while loops, short-circuit logic, explicit exit, syntax-only evaluation.
- Rejection of unsupported source in a skipped branch; actual Z80-computed line counts and line numbers; absent file DOS response.
- Screen switching, optional REU allocation or fallback, and return to bank 1.
- Separate production PRG keyboard entry and BASIC-stub boot; output in actual VIC and VDC memory.

Test logs produced on a development machine: `build/result-no.txt`, `build/result-yes.txt`, `build/vice-no.log`, `build/vice-yes.log`, and `build/shell-vice.log`. Debug symbol labels and memory map are generated in `build/perl.lbl` and `build/perl.map`.

## Hardware verification still needed

For a physical test use a reset native machine, with no valuable data in bank 1 or the REU. Boot from a 1571/1581 disk, try the demo, then try a single source file on Meatloaf device 8. Verify mode switching using the proper video outputs, STOP on a finite-loop test, devices 9/10 selected by CLI, optional REU opt-in, and reentry to BASIC via quit. Do not press RESTORE during handoff. Record C128/ROM revision, peripheral/firmware model, IEC device numbers and optional REU size. No physical tests are represented as passed here.

See the [known limits and plans](Limitations-and-Roadmap). In particular no benchmark has yet established the speed gains of dual CPU handoffs or extended-memory transfers.

---
[Repository source for this page](https://github.com/oodler577/perl128/blob/main/docs/validation.md) · [Wiki home](Home)
