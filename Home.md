# Perl128

**Version 0.03** names the native utilities `PERLDOC128.PRG` and `PROVE128.PRG` and updates the actual KERNAL chainloader accordingly. Perl128 remains a native, direct Perl 5 subset interpreter for the stock Commodore 128. Use all three matching 0.03 PRGs; the in-shell commands remain `perldoc` and `prove`.

The 8502 evaluates source, the Z80 builds a line index, the MMU provides bank-1 scalar storage, and an optional C1764-compatible REU can back that workspace. VIC 40-column output is the default; VDC 80-column display supports 2 MHz evaluation. Source files use native KERNAL IEC access.

[Download Perl128 0.03](https://github.com/oodler577/perl128/releases/tag/v0.03) · [Source repository](https://github.com/oodler577/perl128) · [Versioned docs](https://github.com/oodler577/perl128/tree/v0.03/docs)

## User and developer guide

- [Getting started](Getting-Started)
- [C128 hardware architecture](C128-Hardware-Architecture)
- [Interpreter internals](Interpreter-Internals)
- [Perl language subset](Perl-Language-Subset)
- [Command line and IEC storage](Command-Line-and-IEC-Storage)
- [Examples](Examples)
- [Build and validation](Build-and-Validation)
- [Limitations and roadmap](Limitations-and-Roadmap)
- [40/80-column benchmark](40-and-80-Column-Benchmark)
- [Native perldoc, prove and chainloader](Native-Perldoc-and-Prove)
- [Windows 10 stock VICE setup](Windows-10-Stock-VICE)
- [Historical native tools proposal](Native-Perldoc-and-Prove-Plan)
- [Release 0.03 notes](Release-0.03)
- [Release 0.02 notes](Release-0.02)
- [Release 0.01 notes](Release-0.01)
- [License](License)
- [Changes](Changes)

## Quick start

Use a freshly reset native C128 with no valuable data in bank 1:

```basic
LOAD"PERL128.PRG",8,1
RUN
```

At the Perl128 prompt enter `perl demo.pl Brett`, `perldoc -f print`, or `prove -v basic.t`. The release demo prints "Hello, Brett!" followed by "Total = 55". See the getting-started guide for disk images and device numbers.

## Validation

Stock x128 3.7.1: 24 commands passed on a stock machine and 24 with a 256 KiB REU, including 17 upstream Perl comparisons in each configuration. Actual production screen RAM was checked in both column modes. The canonical names and updated startup ABI were checked in both disk images and legacy/wrong-version recovery was tested. Production native utilities were separately exercised in both display modes, with actual disk loading, TAP/POD responses, status propagation, 1571/1581 and error recovery. Physical C128 hardware and Meatloaf remain unverified. The supported language is narrowly bounded and no speed advantage from the dual-CPU strategy is claimed before benchmarking.

The release docs are versioned with the code. This living wiki includes follow-up measurements and explicitly labeled proposals, and is intended to explain what is actually implemented, rather than imply full Perl compatibility.

Perl128 is available under the same terms as Perl itself: Artistic 1.0 or GPL version 1 or later.
