# Examples

These examples use the documented 0.01 subset and ordinary Perl 5 syntax. Files must be saved as ASCII SEQ data on a Commodore disk. They illustrate the language domain; the [validation transcripts](Build-and-Validation) identify the exact automated invocations tested.

## Hello with an optional argument

```perl
use strict;
use warnings;
my $name = $ARGV[0];
if (!defined($name)) {
    $name = "World";
}
print "Hello, $name!\n";
```

`perl hello.pl Brett` → `Hello, Brett!`; `perl hello.pl` → `Hello, World!`.

## Count and inspect arguments

```perl
use strict;
use warnings;
print "Count: ", scalar @ARGV, "\n";
my $i = 0;
while ($i <= $#ARGV) {
    print $i, ": ", $ARGV[$i], "\n";
    $i++;
}
```

`perl args.pl red green blue`:

```text
Count: 3
0: red
1: green
2: blue
```

## Sum a bounded series

The release disk's `demo.pl` contains an argument-based greeting and this calculation:

```perl
my $total = 0;
for (my $i = 1; $i <= 10; $i++) {
    $total += $i;
}
print "Total = $total\n";
```

`Total = 55`

## Count down with while

```perl
my $n = 3;
while ($n > 0) {
    print $n, "\n";
    $n--;
}
print "Done\n";
```

```text
3
2
1
Done
```

## Choose among branches

```perl
my $n = 7;
if ($n > 10) {
    print "large\n";
}
elsif ($n == 7) {
    print "seven\n";
}
else {
    print "other\n";
}
unless ($n == 0) {
    print "nonzero\n";
}
```

Output: `seven` and `nonzero` on separate lines.

## String operations and lexical scope

```perl
my $name = "outer";
{
    my $name = "inner";
    print $name . " scope\n";
}
$name .= " scope";
print "$name\n";
```

```text
inner scope
outer scope
```

## Syntax check, inline program, status

```text
perl128> perl -c demo.pl
demo.pl syntax OK
perl128> perl -e 'print(1+2*3, "\n");'
7
perl128> perl -e 'exit 7;'
perl128> status
7
```

Do not use a novel Perl128-only keyword for hardware: `screen 80`, `device 9` and `memory reu` are resident-shell commands outside Perl source. Every example above also uses ordinary upstream Perl syntax.

---
[Repository source for this page](https://github.com/oodler577/perl128/blob/main/docs/examples.md) · [Wiki home](Home)
