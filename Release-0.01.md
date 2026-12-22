# Perl128 0.01

The first experimental release of a **native, direct source interpreter** for a strict, deliberately bounded Perl 5 subset on the Commodore 128.

- 8502 interpreter with real Z80 source-line indexing, MMU-backed bank-1 scalar storage, and optional C1764-compatible REU workspace.
- 40-column startup; optional 80-column VDC mode with 2 MHz evaluation.
- Native IEC source reads from configurable device IDs 8–11, with emulated 1571/1581 validation.
- Resident Perl-style command prompt with `-e`, `-c`, `-w`, `--`, `-v` and supported argument access.
- Lexical scalar declarations/assignment, bounded integers and strings, definedness, comparisons, interpolation, conditionals, loops and explicit print/exit.
- No bytecode, remote executor, PETSGI, or Prog8 dependency.

## Downloads

- `PERL128.PRG` — native C128 executable.
- `perl128.d71` — demo disk for the 1571.
- `perl128.d81` — demo disk for the 1581.
- `perl128-0.01.zip` — binaries, source, build and test scripts, documentation, licenses and checksums.
- `SHA256SUMS` — integrity checksums for the release binaries and ZIP.

The PRG is 18,839 bytes. It is loaded on a native C128 with:

```basic
LOAD"PERL128.PRG",8,1
RUN
```

At `perl128>` type `perl demo.pl Brett`, or `perl -e 'print "Hello!\n";'`.

## Validation and limitations

Stock VICE x128 3.7.1: 24 native commands passed without an REU and 24 with a 256 KiB REU (17 host Perl comparison cases in each run); separate production keyboard/screen tests passed in both display modes. Release binaries must match the tested SHA-256 hashes.

No physical C128, Meatloaf, C1764, REU Grande or physical 1571/1581 has been validated yet. Bank 1 is scratch space. Explicit REU opt-in overwrites its 12 KiB workspace. Perl-level filehandles and general arrays, hashes, regex, subroutines and full warning/numeric compatibility are outside this initial release.

Read the [GitHub wiki](https://github.com/oodler577/perl128/wiki) and [versioned documentation](https://github.com/oodler577/perl128/tree/v0.01/docs), especially the hardware architecture and language subset.

Licensed under the same terms as Perl itself (Artistic 1.0 for Perl or GPL version 1 or later). cc65 runtime notices are included.

---
[Versioned source for this page](https://github.com/oodler577/perl128/blob/v0.01/docs/release-0.01.md) · [Wiki home](Home)
