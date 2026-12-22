# Limitations and roadmap

## Scope of 0.01

Perl128 is an experimental initial release implementing a bounded Perl 5 subset with a real C128-native interpreter. It is not a complete upstream Perl port, not a bytecode VM, not a new Perl-like language, and not a network client or PETSGI project.

The [language reference](Perl-Language-Subset) is the target domain. The [test matrix](Build-and-Validation) proves selected paths through the implementation, not every grammar combination. Do not mistake accepted source for formally proven Perl compatibility.

## Known limits and edge behavior

- Most of Perl 5 is intentionally absent: general arrays/hashes, subroutines, regex, modules, references, Unicode, arbitrary numerical types, filehandles, signals, and process execution.
- Explicit capacity limits: 8,191 source bytes, 127-byte string values/literals, 48 active lexical variables, 160-character commands, at most 12 arguments, signed integers -32,767 to 32,767.
- `use strict;` is accepted in the leading pragma region; the lexical-only interpretation is always enforced. Warning semantics are partial, and warning/error wording, channel separation and source position are not guaranteed to match Perl.
- Unsupported constructs are generally rejected before execution, including unsupported statements in unreachable branches. Value-dependent errors may emerge only during evaluation, after output. `-c` does not reproduce Perl's constant folding, compile-time evaluation or all semantic diagnostics.
- General numeric string coercion is not supported. In particular, undef/string increment, nonnumeric unary minus, non-integral division, and numeric overflow are outside the documented equivalent domain. Unsupported numeric conversion during `exit` can overwrite an error status with a converted value in the current snapshot; invalid shell arguments can also report status zero. These are implementation gaps, not additional language features.
- The source filename parser has a 30-byte limit, while real drives have their own shorter filename limits; the native DOS status channel must work. File devices other than those tested and Meatloaf may handle SEQ qualifiers or status differently.
- Bank 1 and opt-in REU workspace are scratch storage. Prior data is not preserved; the cc65 size probe writes beyond the allocated REU pages. Prefer 40 columns with REU-backed evaluation on physical hardware until DMA clock safety is validated. The REU does not yet expand scalar count or source size.
- CPU handoff assumes the native reset's parked Z80. Physical CPU transition, NMIs, timing, keyboard behavior and machine/ROM variants are unverified.
- No speed/performance advantage from Z80 indexing, banked values or REU DMA is asserted until measured. The isolated [40/80 benchmark](40-and-80-Column-Benchmark) provides a first emulator measurement of fast-mode evaluation, not a universal performance ratio. Parsing loops from source trades memory for repeated scan costs.
- The test suite checks a finite set of programs, only in stock VICE. Combined nesting/stack pressure, edge-case shell quoting and pathological data require further tests.

## Proposed native utilities

See [native perldoc and prove](Native-Perldoc-and-Prove-Plan) for the proposed standalone PRGs and command dispatch architecture. Not included in 0.01.

## Priority sequence

| Priority | Candidate work | Rationale |
|---|---|---|
| 1 | Real C128 smoke tests, C1764 on/off, 40/80, RUN/STOP, 1571/1581 and Meatloaf | Establish physical behavior independently of VICE |
| 2 | Broader positive/negative differential tests, warning and status bugs, boundary/stack tests | Strengthen strict-subset promise and rejection reliability |
| 3 | Measure 8502 vs Z80 indexing, MMU copy overhead, REU DMA cost, 1/2 MHz throughput | Optimize based on real evidence |
| 4 | Add bounded Perl-language filehandles and line input/output via IEC | Makes local script data processing practical |
| 5 | General arrays and hashes, wider bank-1 allocation, source paging | Make greater use of stock memory |
| 6 | Optional larger workspaces within C1764's 256 KiB, batched Z80 work | Preserve stock default while enjoying expansion |
| Later | More Perl constructs, e.g. subroutines, text functions and regex | Expand the strict subset in measured increments |

These items are proposals, not delivered features or commitments. The primary target remains the C128, with no Prog8 dependency, no remote executor, and source interpretation. More ambitious features should preserve those constraints and be introduced with explicit grammar and tests.

---
[Repository source for this page](https://github.com/oodler577/perl128/blob/main/docs/roadmap.md) · [Wiki home](Home)
