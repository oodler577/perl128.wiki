# Perl 5 language subset — 0.02

## Compatibility contract

Perl128's design goal is a **strict subset of ordinary Perl 5**: no new Perl-language keywords, operators or platform-specific syntax masquerading as Perl. A portable program in the supported domain should also run in upstream Perl. Platform-specific *filenames and shell commands* are outside the language.

This page documents the implemented grammar and bounded semantic domain, not every program accepted by the current parser. Perl128 is experimental: passing the parser is not sufficient proof of full Perl semantics. Unsupported features commonly fail during pre-validation, but some unsupported values fail only at runtime. The finite [differential suite](Build-and-Validation) is evidence, not a formal proof or a guarantee of identical diagnostics.

## At a glance

| Category | Supported domain |
|---|---|
| Lexical scalars | `my $name`, initialization, assignment, bounded numbers/strings, undef |
| Pragmas | Leading `use strict;` and `use warnings;` only |
| Output | `print` with an explicit expression or comma-separated list |
| Control | Braced blocks, `if`/`elsif`/`else`, `unless`, `while`, C-style `for`, `exit` |
| Input arguments | `$ARGV[index]`, `$#ARGV`, `scalar @ARGV`, `print @ARGV`, `$0` |
| Expressions | Decimal integers, limited strings, arithmetic, comparisons, concatenation, unary and short-circuit operators |
| File I/O | No Perl-language filehandles yet; IEC source selection is a shell feature |
| Functions/modules | Only the specifically listed syntax; no user subroutines or general module loader |
| POD | Column-one documentation directives skipped through =cut or EOF |
| Encoding | ASCII source, LF/CRLF/CR normalized for disk scripts |

## Embedded POD

Ordinary Perl POD can be embedded in an ASCII source file, including between executable statements. The lexer skips a column-one equals sign followed by an ASCII letter and the text through the next =cut line or EOF. Use standard POD formatting, with blank lines around documentation. Source line numbers continue across POD. The offline [perldoc viewer](Native-Perldoc-and-Prove) renders a bounded subset of POD; it is not an extension of Perl syntax.

## Scalar types and declarations

```perl
use strict;
use warnings;

my $count = 12;
my $name = "Brett";
my $unset;
my $other = undef;

$count = 13;
$count += 2;
$count -= 1;
$count++;
$count--;
$name .= " Estrade";
```

- Names begin with an ASCII letter or underscore; remaining characters may include digits. They are case sensitive, at most 23 characters excluding `$`.
- All user variables are lexicals, even without `use strict;`. A name must already be declared before ordinary use or assignment. An inner scope can shadow an outer variable. Blocks and C-style for loops create scopes.
- `my $x;` initializes an undefined held value; `my $x = expression;` initializes one scalar. No list declaration, state/our/local, package variable, reference, or lvalue expression.
- `=`, `+=`, `-=` and `.=` are scalar assignment **statements**, not general expression operators. `$x++;` and `$x--;` are numeric post-increment/decrement statements. Restrict these to initialized numeric values; Perl's string auto-increment and undef increment warning edge cases are not supported.
- Persistent values are tagged undefined, integer, or string. There is no full Perl SV representation, dualvar magic, reference counting, tie, or arbitrary precision.
- `defined($x)` or `defined $x` tests definedness. Undefined values are false, convert to an empty string for string contexts and zero for numeric contexts, with limited optional warnings.

Examples of lexical shadowing:

```perl
my $x = 10;
if (1) {
    my $x = 20;
    print $x, "\n";
}
print $x, "\n";
```

Output: `20`, then `10`, each on its own line.

## Integers and coercion

Decimal integer literals run from 0 through 32767. Prefix minus permits negative values down to -32767. No leading zeroes except literal `0`. The internal arithmetic uses 32-bit signed longs for intermediate calculation and checks the smaller language domain for results.

| Example | Meaning |
|---|---|
| `7 + 3` | 10 |
| `7 - 3` | 4 |
| `7 * 3` | 21 |
| `12 / 3` | 4 |
| `7 % 3` | 1 |
| `-7 % 3` | 2 (modulo follows divisor sign) |
| `2 + 3 * 4` | 14 |
| `(2 + 3) * 4` | 20 |
| `"12" + 3` | 15 |
| `+"001"` | "001" (unary plus leaves value unchanged) |

Division must have a nonzero divisor and an integral result. `1 / 2`, numbers outside range, arbitrary decimal fractions/exponents, hexadecimal, binary, octal and integer separators are outside the domain. Numeric conversion accepts an optional leading sign, decimal digits and surrounding ASCII space/tab/LF, within the same bound. It rejects general Perl prefix-numeric or float coercion instead of silently approximating it. Keep unary minus within numeric inputs; Perl's special handling of nonnumeric strings is not implemented.

All arithmetic, comparison and assignment involving integers should stay within the defined bounds. Constant-folding behavior and overflow diagnostics are not identical to upstream Perl.

## Strings

- Single quotes: no variable interpolation. `\\` and `\'` escape backslash or single quote. Other backslash pairs are preserved.
- Double quotes: interpolate ordinary lexical scalar names or `$0`. No array interpolation, braced interpolation, package-qualified names, dereference, or `$ARGV[0]` inside a string. Use comma-separated arguments or concatenate explicitly.
- Double-quoted escapes: `\n`, `\r`, `\t`, `\\`, `\"`, `\$`, `\@`. Other escape sequences are outside the subset.
- Source spelling and decoded string values are limited to 127 bytes, including any expanded interpolation but excluding the NUL terminator. Embedded NUL and Unicode are unsupported.
- `.` concatenates values after string conversion; `.=` modifies a scalar. The result must fit the string bound. Strings compare lexicographically with the implementation's ASCII ordering, not locale collation.

```perl
my $person = "Brett";
my $s = "Hello, " . $person;
$s .= "!";
print "$s\n";
print 'Price: $5', "\n";
print "first\tsecond\n";
```

The screen maps output to PETSCII, so not every ASCII punctuation/control byte has a visually identical glyph on the physical display. The test transcript records raw ASCII before screen conversion. There is no UTF-8 decoding or terminal escape-sequence support.

## Expressions and operator precedence

Highest to lowest, for the supported binary operators:

| Level | Operators | Notes |
|---|---|---|
| Grouping / primary | `(expr)`, literal, scalar, ARGV access | Explicit parentheses recommended |
| Prefix | `!`, unary `+`, unary `-` | Unary plus is identity; numeric minus only |
| Multiplicative | `* / %` | Integral, bounded arithmetic |
| Additive | `+ - .` | Binary arithmetic or string concatenation |
| Named unary | `defined expr` | `defined(expr)` explicitly groups argument; use parentheses in mixed expressions |
| Relational | `< <= > >= lt le gt ge` | Numeric vs string operators are distinct |
| Equality | `== != eq ne` | Numeric vs string equality |
| Logical AND | `&&` | Short-circuit, returns an operand |
| Logical OR | `||` | Short-circuit, returns an operand |

The binary parser groups operators at the same level left-associatively, except successive unparenthesized comparisons at the same comparison tier are rejected. Comparison and logical negation produce numeric 1 for true and the empty string for false. Truth is false for undef, integer 0, empty string and exactly the string "0". The string "00" is true. Short-circuited right-hand operands are parsed, but not executed.

```perl
my $n = 3;
my $kind = "CAT";
if (($n >= 2) && ($kind eq "CAT")) {
    print "yes\n";
}

print 0 || "fallback", "\n";
print 1 && "second", "\n";
```

Outside this table: exponentiation, bitwise operators, range, ternary, regex bindings, `//`, word logical `and/or/not`, comma expressions, assignment expressions, preincrement, reference constructors and method calls.

## Statements and grammar

Statements terminate in semicolons where indicated. A final semicolon cannot be omitted. Curly braces are required for complete compound statements; a control block does not need a semicolon after its final brace. Empty statements and empty blocks are accepted. Parentheses are mandatory around conditions.

| Statement shape | Notes |
|---|---|
| `;` | Empty statement |
| `{ statements }` | Lexical block |
| `use strict;` / `use warnings;` | Only at script beginning, top level |
| `my $x;` / `my $x = expr;` | Single scalar declaration |
| `$x = expr;` / `$x += expr;` / `$x -= expr;` / `$x .= expr;` | Scalar assignment |
| `$x++;` / `$x--;` | Numeric post operations |
| `print expr, expr;` / `print(expr, expr);` | Explicit nonempty list; `@ARGV` allowed as list item |
| `if (expr) { ... } elsif (expr) { ... } else { ... }` | Zero or more elsif, optional else |
| `unless (expr) { ... } else { ... }` | Negated initial condition |
| `while (expr) { ... }` | Reevaluate condition each iteration |
| `for (my $i = expr; expr; $i++) { ... }` | C-style loop; init/step are supported assignment shapes; step cannot declare |
| `exit;` / `exit expr;` | Ends current invocation, not the resident shell |

For a C-style loop any of the three header clauses may be empty; an empty condition is true. Prefer a finite bound. Do not use a foreach list/range, `last`, `next`, `redo`, `do` loops, labels or postfix modifiers such as `print $x if $x;`. For and while execute the original body source, not compiled instructions. RUN/STOP is polled at statement and loop boundaries; physical STOP behavior is not yet validated.

```perl
my $total = 0;
for (my $i = 1; $i <= 10; $i++) {
    $total += $i;
}
print "Total = $total\n";
```

Output: `Total = 55` plus newline.

## Argument access

The shell constructs an immutable argument vector. It exposes the following *ordinary Perl* syntax in limited read contexts:

| Form | Result |
|---|---|
| `$ARGV[0]` | First script argument; no argument gives undef |
| `$ARGV[$i]` | Integer index, with negative indices counted from the end |
| `$#ARGV` | Final index, -1 when empty |
| `scalar @ARGV` | Number of arguments |
| `print @ARGV, "\n";` | Concatenates arguments with no automatic separator |
| `$0` | Script name as supplied, including IEC device prefix if present; "-e" for inline code |

`$ARGV[expr]` requires the opening bracket directly after the name in this lexer. `scalar @ARGV` must use the shown form, rather than an arbitrary list/context expression. General arrays, array assignment, `shift`, `push`, `pop`, `join`, `split`, slices and `@ARGV` interpolation are unavailable. Arguments are strings; numeric operations require admissible decimal conversion.

```perl
my $name = $ARGV[0];
if (!defined($name)) {
    $name = "World";
}
print "Hello, $name!\n";
print "Argument count: ", scalar @ARGV, "\n";
```

For exact command-line syntax see [command line and storage](Command-Line-and-IEC-Storage).

## Features not implemented

| Area | Not in 0.02 |
|---|---|
| Collections | General arrays, hashes, lists, slices, references |
| Functions | User-defined subroutines, prototypes, signatures, recursion, arbitrary builtins |
| Text processing | Regex, substitution, transliteration, `q/qq/qw`, heredocs, string repetition, Unicode |
| I/O | Perl `open`, `close`, `read`, `<FH>`/diamond, file tests, STDIN, filehandles, pipes |
| Language/runtime | Packages, OO, modules other than exact leading pragmas, `eval`/`require`, exceptions, formats, special variables except listed ones |
| Arithmetic | Floating point, wide arithmetic, arbitrary Perl numeric coercion, bitwise operators |
| Operating system | Process launching, network operations, signal handling, shell redirection, environment access |
| Pragmas | General feature/version imports, `no strict`, warning categories, lexical warning removal |

`use strict;` is admitted but does not toggle implementation rules; the lexical-only restriction is always enforced. `use warnings;` and `-w` enable a limited uninitialized-value warning mechanism. Warnings and errors appear on the same screen as output. Neither produces upstream Perl's full warning categories, exact wording, diagnostic stream separation or compile-time behavior.

## Explicit capacity limits

| Resource | 0.02 limit |
|---|---:|
| Raw disk source bytes before newline normalization | 8,191 |
| Source buffer including terminator | 8,192 |
| Input line | 160 ASCII characters |
| Shell words (including command and options) | 15 |
| Script arguments | Up to 12, subject to the shell word and byte bounds |
| Live lexical scalars | 48 in total, including inner scopes |
| Scalar identifier | 23 characters |
| Bare identifier token spelling | 127 bytes |
| Quoted literal spelling and resulting string | 127 bytes each |
| Decimal integer range | -32,767 through 32,767 |
| Lexical scope depth | 10 (C-style for header consumes a scope too) |
| Expression recursion counter | 10 (not simply a count of parentheses) |
| Indexed newlines | First 510; later lines scanned linearly |

Reusing a slot after scope exit does not consume an additional live slot. The REU option changes where the 48 slots live, not these limits. A value may fail at runtime even after syntax-only validation succeeds. Other edge cases may expose parser or status-handling bugs; see [limitations](Limitations-and-Roadmap).

---
[Repository source for this page](https://github.com/oodler577/perl128/blob/main/docs/subset.md) · [Wiki home](Home)
