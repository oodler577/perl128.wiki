# 40 versus 80 columns: clock benchmark

**Follow-up measurement against the Perl128 0.01 evaluator; not a new release.**

The 80-column VDC display does not need the VIC-II's display fetches. The VIC-II clock-control register `$D030` bit 0 permits the 8502 to run in fast mode, nominally 2 MHz; the VIC 40-column video output is then unavailable. The normal visible-VIC mode uses 1 MHz. Refresh and I/O accesses can still force slower cycles. See the [C128 Programmer's Reference Guide, 2 MHz operation](https://www.pagetable.com/docs/Commodore%20128%20Programmer%27s%20Reference%20Guide.pdf#page=599) and [C128 System Guide, section 5.8](https://commodore.ca/manuals/128_system_guide/sect-05.htm).

Perl128 0.01 already exploits this: `screen 80` permits fast interpretation, while the command prompt and IEC source loading remain at 1 MHz. The Z80 handoff temporarily slows the 8502 and restores the previous mode. There is no language-level cycle quota, extra instruction budget, or increased memory/string/variable limit resulting from 80 columns. The automated VICE test cycle cap is a harness setting, not the target interpreter's runtime limit.

## Method

`tests/clockbench.c` links the same `src/interp.c` and `src/hardware.s` as the published runtime. In a stock VICE x128 3.7.1 C128, with the standard RAM-bank-1 driver and no REU, it repeatedly validates and interprets this finite program:

```perl
my $i = 0;
my $n = 0;
while ($i < 800) {
    $n += 1;
    $i++;
}
if ($n == 800) {
    exit 7;
}
exit 9;
```

KERNAL clock ticks (jiffies) are measured around the complete interpreter call, including Z80 line indexing, validation and evaluation, with clock mode selected as in the production shell. No source reads or display printing occur inside the timed program. A returned status of 7 confirms the full workload. Mode switching and reporting happen outside the timed run except for the fast/slow calls. VICE warp is used only to make the host tests finish sooner; the measurement is in emulated jiffy ticks, not host wall time.

## Results

| Display | Run 1 (jiffies) | Run 2 (jiffies) | Mean |
|---|---:|---:|---:|
| VIC 40 columns / 1 MHz | 4,211 | 4,211 | 4,211.0 |
| VDC 80 columns / 2 MHz | 2,018 | 2,020 | 2,019.0 |

**Observed ratio: 2.086×** (40-column time / 80-column time). Both modes returned 7 in every run.

This is a narrowly scoped, emulator-based benchmark of a banked-scalar and source-loop workload, not a hardware frequency measurement or a universal 2.086× promise. At 1 MHz visible VIC display fetches can contend for the bus; the actual speed ratio can therefore differ from the nominal 2:1 clock rate. Disk I/O latency, display output, MMU/REU transfer overhead and Z80 work vary by workload. No REU/2 MHz combination or physical C128 has been benchmarked. The Z80 benefit itself is not separately measured.

## Reproduce

Use the source tree's main branch containing this benchmark, plus compatible C128 and drive ROMs for stock x128. As in the validation guide:

```sh
VICE_ROM_PATH=/path/to/vice/data make bench-clock
```

The test builds a distinct `build/CLOCK.PRG` rather than modifying `PERL128.PRG` or the 0.01 artifacts. It creates a D71 image, launches the program in VICE, extracts the native result file, verifies four successful runs, prints the tick samples and computes the ratio. See [raw benchmark evidence](https://github.com/oodler577/perl128/blob/main/docs/evidence/clock-0.01.txt). The benchmark is additional evidence and not part of the 24-command release conformance suite.

---
[Repository source for this page](https://github.com/oodler577/perl128/blob/main/docs/clock-benchmark.md) · [Wiki home](Home)
