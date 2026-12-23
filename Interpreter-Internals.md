# Interpreter internals

Perl128 0.03 is a direct, two-pass **source interpreter**. Its own implementation is compiled from C and assembly into native machine code. The input Perl program remains ASCII bytes in a bounded buffer throughout the invocation.

## Code organization

| File | Role |
|---|---|
| [src/main.c](https://github.com/oodler577/perl128/blob/main/src/main.c) | Startup, resident prompt, command tokenizer, argv, IEC source loader, screen and memory selection, test driver |
| [src/interp.c](https://github.com/oodler577/perl128/blob/main/src/interp.c) | Lexer, precedence parser, scalar operations, scopes, statement evaluation, validation |
| [src/interp.h](https://github.com/oodler577/perl128/blob/main/src/interp.h) | Limits and shared state interface |
| [src/hardware.s](https://github.com/oodler577/perl128/blob/main/src/hardware.s) | 8502 wrapper and native Z80 worker; KERNAL STOP polling |
| [src/ascii.h](https://github.com/oodler577/perl128/blob/main/src/ascii.h) | Identity character map for source/lexer literals; explicit PETSCII boundary conversion in main |
| [Makefile](https://github.com/oodler577/perl128/blob/main/Makefile) | Native C128 build and tests |

## One invocation

```mermaid
flowchart TD
    P["Resident command"] --> A["Tokenize options and argv"]
    A --> B["Read SEQ or inline source"]
    B --> C["Z80 index"]
    C --> D["8502 parse with run=0"]
    D --> E{"Supported syntax?"}
    E -- No --> F["Error and prompt"]
    E -- Yes --> G{"-c?"}
    G -- Yes --> H["Syntax OK and prompt"]
    G -- No --> I["Reset scope and scan source again"]
    I --> J["Evaluate with run=1"]
    J --> K["Status and prompt"]
```

1. The shell compacts words in its command buffer and retains pointers to argument strings. An invocation resets options, argument count and execution status.
2. Disk scripts are read into `source[]` and normalized; `-e` copies one shell word into the same buffer. Neither stage runs Perl code.
3. The Z80 counts line endings and writes a line-start table; it returns to the 8502 before any parser work.
4. The first pass sets `run=0`. The recursive statement parser covers the complete source, including branches that would not be taken. It validates supported statement shapes and name lookup. It may initialize scalar scratch records, but it does not print program output, execute assignments, call Perl code, loop repeatedly or honor a Perl `exit`.
5. `-c` stops after that pass and prints a syntax result. Otherwise the evaluator resets lexer position, active slot count, nesting, warning state and stop/error flags, and starts the same parser with `run=1`.
6. Interpretation proceeds until end-of-file, runtime failure, `exit` or RUN/STOP. The resident shell remains active.

The validation pass is a restricted grammar check, not the upstream Perl compiler. It does not perform constant folding, a separate semantic analysis of every value-dependent operation, or guarantee that execution will succeed. Unsupported expressions are rejected as encountered; value-dependent limits and incomplete edge semantics are documented in [the subset](Perl-Language-Subset).

## Lexer and expressions

`next()` advances the byte offset, keeping token kind, spelling, literal value, start/end offsets, and quote type. The lexer recognizes ASCII identifiers, scalar names, specific ARGV forms, decimal integers, quoted strings, operator tokens, comments and punctuation. `seek(offset)` repositions the lexer on the original source.

`expr(value, precedence, run)` uses a precedence-climbing parser. `primary()` handles basic literals, variable lookup, parentheses, the supported prefix operations and ARGV forms. For a binary operation it parses the RHS recursively at the next precedence level. A short-circuited RHS is still parsed with execution disabled. There is no AST or instruction stream retained between calls.

Each expression operates on a tagged value in bank-0 C temporaries. The persistent lexical-scalar workspace lives in bank 1 by default, or the opt-in REU. Number conversions are explicit rather than Perl's full dual-valued SV model. String operations use bounded NUL-terminated ASCII buffers; values beyond the documented domain fail. See [hardware architecture](C128-Hardware-Architecture) for sizes and address details.

## Control flow on source offsets

- Blocks push a scope depth, evaluate or validate statements, then drop metadata for that depth. Reverse lookup implements normal innermost lexical selection.
- For `if`/`unless` only the selected arm executes. Other arms are still parsed without execution, including conditions after a true arm.
- A `while` records the condition's source offset. Each successful iteration seeks back to that offset, reevaluates and parses the body again. A false test still checks its body without executing.
- A C-style `for` enters a loop scope, parses the initializer, records condition, step, body and post-body offsets, and validates the step without evaluating it on the first parse. Subsequent iterations seek to step, condition and body in source order. At termination it seeks to the statement after the body.
- RUN/STOP is polled at statement and loop boundaries, not after every machine instruction. `exit` and errors set execution flags observed by the recursive parser.

There are no jumps encoded into bytecode. Loop source seeks and repeated parsing trade speed for small memory footprint and simple direct interpretation. This is the main performance area to benchmark before tuning.

## Diagnostics

The lexer records the offset of the current token. `line_at()` converts it to a one-based line number using the Z80-produced addresses; beyond the 510-entry region it scans forward from the last indexed boundary. The Z80 count is always 1 + number of LF bytes, even if a final LF leaves an empty last line.

The first failure prints a concise message, script name and line number (when the evaluator is reached), and usually sets status 255. Since a parser operation may have already fetched its next token, the location is not guaranteed to match upstream Perl's exact token or wording. Warning and ordinary output share the same screen, not separate redirectable descriptors. STOP sets status 130. At a prompt, `status` reports the previous command's stored byte.

## Why this design

The source-first approach avoids allocating an AST, opcode cache, or VM instruction store in the small address space. A dedicated Z80 indexing task is a real workload with only one handoff per invocation. Extended-memory slots keep values outside the main 8502 workspace while leaving names and evaluation temporaries locally addressable. These choices are measured by correctness tests, not yet by physical timing or exhaustive compatibility benchmarks.

## Native tool dispatch

See [the low-memory chainloader](Native-Perldoc-and-Prove) for the real PRG-to-PRG handoff. Both Perl128 and prove link the same source interpreter; perldoc does not link it. The TAP consumer intercepts ASCII output during evaluation. The lexer skips POD while preserving source offsets.

---
[Repository source for this page](https://github.com/oodler577/perl128/blob/main/docs/internals.md) · [Wiki home](Home)
