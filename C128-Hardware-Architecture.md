# C128 hardware architecture

**Applies to Perl128 0.03.** The intent is to exploit the stock Commodore 128 first, without requiring an expansion, accelerator, CP/M environment, or internet connection. Status in this document describes implemented code; timings and hardware behavior are verified in stock VICE unless explicitly stated otherwise.

## Resource inventory

| C128 resource | Actual use in 0.03 | Not yet used directly |
|---|---|---|
| MOS 8502 | Native interpreter, token scanner, expression evaluation, scope handling, shell, KERNAL I/O | Hand-optimized parser, independent asynchronous work |
| Zilog Z80 | One batched source-line-index operation per invocation | Parsing, arithmetic, strings, continuous scheduling |
| 8722 MMU | Bank selection during CPU handoff; cc65 extended-memory transfers to/from bank 1 | Custom bank allocator, relocated zero page/stack, expanded bank paging |
| Bank 0, 64 KiB | Interpreter, C runtime, ASCII source buffer, line index, variable names, parser temporaries | Putting all 64 KiB under interpreter control |
| Bank 1, 64 KiB | Default lexical-scalar workspace through `c128_ram_emd` | Arrays, hashes, source paging, dynamic allocation of most of bank 1 |
| VIC-II / screen editor | 40-column prompt and output; default, 1 MHz | Bitmap/graphics, direct color RAM programming |
| VDC / screen editor | Optional 80-column prompt and output; interpreted work at 2 MHz | VDC RAM as general storage, direct VDC-register rendering |
| C1764 REU (256 KiB) | Optional DMA-backed scalar workspace, first 48 pages | Remaining REU capacity, larger REU requirements |
| IEC/KERNAL | Program loading and SEQ source reads, devices 8–11; DOS status reads | Perl-language filehandles, custom fastloader, direct burst implementation |
| CIA / keyboard / interrupts | Stock KERNAL keyboard, STOP polling and screen/disk services | Custom interrupt handlers or timer scheduling |
| SID, cartridges, user port | No direct use | Audio, function ROMs, user-port/network extensions |

Both CPUs are genuinely used, but **they share the bus and never run simultaneously**. This is cooperative processor handoff, not multiprocessing in parallel.

## System overview

```mermaid
flowchart TD
    A["8502 resident shell"] --> B["KERNAL IEC source read"]
    A --> C["Inline source"]
    B --> D["Bank 0 ASCII buffer"]
    C --> D
    D --> E["Z80 newline scanner"]
    E --> F["Bank 0 line index"]
    F --> G["8502 validation and evaluation"]
    D --> G
    G <-->|"MMU transfers"| H["Bank 1 scalar slots"]
    G <-->|"Optional REU DMA instead"| I["C1764 scalar slots"]
    G --> J["KERNAL screen editor"]
    J --> K["VIC 40 / VDC 80"]
```

`src/main.c` owns the resident command shell and I/O, `src/interp.c` the parser and evaluator, and `src/hardware.s` the native assembly bridge. The compiler produces 8502 machine instructions and links the Z80 worker's opcode bytes with resolved 16-bit operand addresses. The *Perl source* is not compiled.

## Processor handoff in detail

The native C128 startup sequence initially activates its Z80 and hands off to the 8502. Perl128 relies on this normal native-mode firmware arrangement. It does not start from an arbitrary suspended Z80 program or CP/M session.

`index_source()` runs before validation, including `-c`. The 8502 wrapper performs the following steps:

1. Saves the processor status (`PHP`) and disables maskable IRQs (`SEI`).
2. Saves the configuration register at `$FF00`, then selects `$3E` (bank 0 RAM with I/O accessible).
3. Saves `$D030` (clock register), clears its fast-mode bit, and saves the MMU mode register `$D505`. The handoff operates with the 8502 at 1 MHz.
4. Saves the three RAM bytes at `$FFEE–$FFF0`, and patches that location with a Z80 `JP worker` instruction (opcode `$C3` plus relocated address).
5. Clears bit 0 of `$D505`, transferring execution to the parked Z80; the 8502 waits at its continuation.
6. The Z80 selects `$3F` (bank 0 all RAM), uses `HL` for the source pointer, `BC` for the byte count, `DE` for the line count (initially 1), and `IY` for the line-index write pointer.
7. The worker scans every byte. On LF, it increments the line count and stores the 16-bit address immediately following the LF for the first 510 boundaries. It writes the full line count to shared bank 0 and jumps to `$FFE0`, the native firmware handoff back to 8502.
8. The 8502 restores the three trampoline bytes, saved processor-selection mode, speed, memory configuration, and status, then returns to the C evaluator.

```mermaid
sequenceDiagram
    participant M as 8502
    participant R as Bank 0 RAM
    participant Z as Z80
    M->>R: Save and patch JP
    M->>Z: Select Z80
    Z->>R: Scan source
    Z->>R: Write count and offsets
    Z->>M: Firmware handoff
    M->>R: Restore JP and MMU
    M->>M: Validate and evaluate
```

The shared region is both the work input and result mailbox; no second copy of the script is transferred. The index is diagnostic metadata: the 8502 uses binary search in the indexed range and a linear scan from line 511 beyond it. No source tokens or executable instructions are persisted in the index. Repeated invocations exercise this transfer repeatedly.

**Safety and performance:** the IRQ mask does not make NMIs safe. Start from a freshly reset native C128 and avoid RESTORE/external NMIs during the handoff. The 8502 clock is restored afterward, and high-level code restores 1 MHz at the prompt. The Z80 indexer's correctness is exercised in the emulator; no speedup over an optimized 8502 scan is claimed. Real-machine handoff timing and extensions with unusual memory configurations are untested.

## Bank 0 memory budget

These are the observed production build addresses from `build/perl.map` and `build/perl.lbl` for the Ubuntu 24.04 package cc65 2.19-1. They are linked addresses, not fixed ABI promises. All ranges below are inclusive.

| Region | Address | Bytes |
|---|---|---:|
| cc65 zero-page allocation | $0002–$001B | 26 |
| Native chainloader reservation | $1300–$15FF | 768 (318-byte controller) |
| Shared command mailbox | $1600–$16AD | 174 |
| BASIC SYS stub (PRG load) | $1C01–$1C0C | 12 |
| Startup / ABI header | $1C0D–$1C70 | 100 |
| One-time initialization | $1C71–$1C7C | 12 |
| Native code, libraries, Z80 worker | $1C7D–$60A9 | 17,453 |
| Read-only data | $60AA–$6A41 | 2,456 |
| Initialized data | $6A42–$6AB0 | 111 |
| INIT | $6AB1–$6ACA | 26 |
| BSS | $6ACB–$9872 | 11,688 |
| Unallocated linker headroom before reserved stack | $9873–$A7FF | 3,981 |
| cc65 software stack reservation | $A800–$BFFF | 6,144 |

The PRG file is **20,146 bytes**, including its two-byte load-address header. BSS and software stack reservation are runtime memory, not bytes in the PRG. The regular C128 linker region is constrained by the existing memory configuration and ROM/KERNAL environment; "64 KiB bank 0" is not 64 KiB of freely available heap. The 8502 also uses its hardware stack in page 1 and the C runtime's zero-page allocation; normal screen and KERNAL state remain in use.

Large BSS components:

| Item | Size / placement |
|---|---|
| ASCII source `source[8192]` | 8,192 bytes, `$6BE5–$8BE4`; 8,191 usable source bytes + NUL |
| `line_count`, `source_len` | Two bytes apiece, `$8C02` and `$8C04` |
| Line index `line_index[511]` | 1,022 bytes at `$9153–$9550`; 510 populated entries maximum |
| Lexical names and depth | 48 entries × (24-byte name + depth byte) = 1,200 bytes |
| Other persistent state | Shell buffers, token spelling, evaluation temporaries, native/runtime state |

PERLDOC128.PRG is 6,096 bytes (BSS ends at $5524); PROVE128.PRG is 20,362 bytes (BSS ends at $99F9, with 3,590 bytes of pre-stack linker headroom). They reuse the same bank-0 application area over time, not concurrently. PROVE links the same evaluator and Z80 bridge; PERLDOC only needs screen, IEC and source-buffer code. See [the chainloader map and ABI](Native-Perldoc-and-Prove).

The map files and linker symbols remain the authority for alternative builds. Neither RAM under ROM nor every byte of screen/VDC memory is assumed free. Scope and expression nesting are capped to limit stack pressure, although all worst-case recursion combinations have not been exhaustively tested.

## Bank 1: actual storage, not a capacity claim

The evaluator deliberately keeps metadata in bank 0 and values in extended memory. The `Var` record consists of a 24-byte name (23 characters plus terminator) and a scope depth. Each live scalar owns one 256-byte logical EMD page, indexed 0 through 47.

A `Value` has an 8-bit type (undefined, number or string), a signed `long` numeric field (32 bits on cc65), and a 128-byte string buffer. In this toolchain the packed record is 133 bytes. The numerical *language range* is smaller: -32,767 through 32,767. Up to 6,384 bytes of actual records occupy 12,288 bytes of logical page space.

- `memory bank1` installs cc65's `c128_ram_emd`. It makes C128 bank-1 storage accessible through the library's mapping/copy routines, without the C interpreter needing to run from bank 1.
- `get_value()` and `set_value()` configure `struct em_copy` with page number, offset 0, a pointer to a bank-0 value, and `sizeof(Value)`. Transfers use `em_copyfrom()` and `em_copyto()`.
- Declarations allocate the next slot initialized to undef; lookup searches live metadata backward; leaving a scope releases its slots for reuse. There is no general heap, garbage collector, variable-sized record, or persistence across invocations.
- Validation may initialize scratch records even when no Perl program statements execute. Old BASIC variables and other data in this workspace are not preserved.

The cc65 driver determines the physical mapping of its logical pages; the application does not assume that page 0 starts at physical bank-1 address `$0000`. No other bank-1 capacity is claimed to be allocated. The main advantage is avoiding a 6 KiB table of persistent value records in already constrained bank 0.

## C1764 optional REU

The stock machine starts on the bank-1 driver. `memory reu` uninstalls the active driver and requests `c128_reu_emd`. The driver performs hardware detection; the interpreter requires at least 48 pages and otherwise attempts to fall back to bank 1.

The same EMD page-number and copy API selects the REU instead of bank 1, using the driver's DMA transfers. Both storage modes support the same 48 lexical variables. The REU option is not a separate Perl language mode; it does not enable larger scripts or additional scalars yet. It does not depend on a REU Grande or any capacity beyond C1764 limits.

| REU measure | Value |
|---|---:|
| C1764 capacity | 256 KiB (1,024 pages) |
| Application workspace | 48 × 256 = 12,288 bytes (12 KiB) |
| Record payload at 48 live slots | 6,384 bytes |
| Remaining capacity outside application workspace | 244 KiB |

**Opt-in is destructive to the scratch workspace and the size probe.** Back up the entire REU first. cc65 2.19's [C128 REU driver INSTALL routine](https://github.com/cc65/cc65/blob/V2.19/libsrc/c128/emd/c128-reu.s) probes bank capacity by writing a test byte at offset zero in selected expansion banks, which can overwrite data beyond Perl128's first 12 KiB (including on larger REUs). In addition, the driver does not explicitly slow the 8502 for DMA, so beginning in 0.02 the suite keeps REU-backed evaluation slow even when displaying 80 columns. The C128 reference guide specifies slow speed for DMA operations. Real-device DMA timing is still unverified. A future bounded C1764-safe driver or guarded transfer wrapper should avoid wider/destructive probing where possible.

## Video, keyboard and clock

The startup path explicitly selects 40 columns and calls `slow()`. `screen 80` invokes the stock screen editor's VDC mode through cc65 `videomode()`; `screen 40` restores VIC mode. Neither option allocates VDC VRAM as extended memory. Both use KERNAL CHROUT for output and GETIN for keyboard input.

| Phase | 40 columns | 80 columns |
|---|---|---|
| Resident prompt and IEC source read | 1 MHz | 1 MHz |
| Validation/evaluation on 8502 | 1 MHz | `fast()` requests 2 MHz |
| CPU handoff | 1 MHz | Wrapper forces 1 MHz and restores previous speed |
| After execution | 1 MHz | 1 MHz |

**Measured 80-column advantage:** a follow-up benchmark of the release evaluator with bank-1 values and 800 source-loop iterations took an average of 4,211 KERNAL jiffy ticks in VIC/40 mode and 2,019 in VDC/80 mode: about 2.086× faster in stock VICE. This is evidence for the clock-mode change on one CPU-bound workload, not a general or physical-hardware speed claim; I/O and refresh still constrain throughput. See [the reproducible clock benchmark](40-and-80-Column-Benchmark). The 2 MHz mode changes the number of CPU cycles available per elapsed time, not the interpreter's memory bounds or supported language.

At the prompt, PETSCII letters are converted into ASCII command bytes. Output converts ASCII letters/newlines back to PETSCII, with the lower/uppercase character set selected via CHROUT 14. Some ASCII punctuation has a different PETSCII glyph. There is no graphical terminal or software Unicode renderer. RUN/STOP polling uses KERNAL `$FFE1` during statement and loop execution; physical interruption remains unverified.

## IEC storage

The system uses native KERNAL library operations `cbm_open`, `cbm_read`, `cbm_close` and `cbm_k_readst`. It reads source before entering fast mode. Logical file 2 / secondary address 2 is used for the source channel, with a SEQ/read qualifier; logical file 15 / secondary address 15 checks Commodore DOS's two-digit status. Read happens in chunks of up to 256 bytes, normalizing CR/CRLF to LF and checking the ASCII byte range.

VICE tests use a 1571 (D71) and 1581 (D81) with true-drive emulation. The code is device-number configurable. KERNAL chooses its own disk communication mechanisms; Perl128 implements no custom serial burst routine, drive firmware, or Meatloaf-specific protocol. See [command line and storage](Command-Line-and-IEC-Storage) for actual filenames, source format and hardware setup.

## Technical references

- [Source: native CPU bridge](https://github.com/oodler577/perl128/blob/main/src/hardware.s), [evaluator and memory transfers](https://github.com/oodler577/perl128/blob/main/src/interp.c), [shell and KERNAL calls](https://github.com/oodler577/perl128/blob/main/src/main.c).
- Raffaele Intorcia, [Z80/8502 switchover](https://intoinside.github.io/2023/07/07/running-z80/).
- [cc65 C128 platform documentation](https://cc65.github.io/doc/c128.html) and [extended memory API](https://cc65.github.io/doc/funcref.html).
- [Build and test evidence](Build-and-Validation); [limits and roadmap](Limitations-and-Roadmap).

---
[Repository source for this page](https://github.com/oodler577/perl128/blob/main/docs/hardware.md) · [Wiki home](Home)
