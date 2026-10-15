# Calculator

The calculator answers as soon as a query looks like math. No prefix is needed: `2^10 / 3`, `sqrt 2` and `2pi` all work on their own. `=` shows only calculator results, and makes it answer things that don't look like math by themselves, such as `= pi`. `Enter` copies the answer.

| | |
|---|---|
| Prefix | `=` (no space needed) |
| Without the prefix | Yes |
| Plugin id | `calc` |

Units, currency, generators, time and colours are separate plugins, each with its own page: [[Units]], [[Currency]], [[Generators]], [[Time]] and [[Colors]]. See [[Plugins]].

## Examples

| Type | What it does |
|---|---|
| `=2^10 / 3` | Math, without the prefix too |
| `=sqrt 2 + pi` | Functions and constants |
| `=0xff to bin` | Convert between hex, binary, octal and decimal |
| `=0b1010 & 0xf` | Bitwise operators |

Type `=` alone to see these in the search bar.

## Math

| Type | Result |
|---|---|
| `2+2*3` | `8` |
| `(1+2)*3` | `9` |
| `2^10`, `2**10` | `1024` |
| `17 // 5` | `3` (floor division) |
| `10 mod 3`, `10 % 3` | `1` |
| `5!` | `120` |
| `1/3` | `0.333333333333333` |
| `2pi`, `3(4+1)` | Implicit multiplication |

**Functions:** `sqrt cbrt abs exp sin cos tan asin acos atan atan2 sinh cosh tanh ln log log2 log10 floor ceil round trunc sign min max pow hypot gcd lcm avg sum deg rad fact`

- `log(x)` is base 10, and `log(x, b)` is base `b`.
- Trigonometry works in radians. `deg()` and `rad()` convert.

**Constants:** `pi` (or `π`), `e`, `tau`, `phi`

## Developer math

| Type | Result |
|---|---|
| `0xff + 1` | `256`, plus rows for hex `0x100`, binary and octal |
| `0b1010 \| 0b0101` | `15` |
| `7 xor 3` | `4` |
| `~0` | `-1` |
| `1 << 16` | `65536` |
| `0xff & 0x0f` | `15` |
| `255 to hex` | `0xFF` |
| `0xff to dec` | `255` |
| `1234 in bin` | `0b0100 1101 0010` |
| `0b1111 to oct` | `0o17` |

- Number literals: `0x…`, `0b…`, `0o…`. Underscores are allowed (`1_000_000`).
- When bitwise operators or base literals are used, the result also shows hex, binary and octal rows.
- Shift amounts are limited to 0 to 1024.

## Settings

None.

## GNOME Calculator

GNOME Calculator's own search source is **off by default**, because this plugin covers it. Turn it back on with `qryg source on calculator`. Its answers then use the answer-first style too (`qryg feature off calculator-style` shows them GNOME's way).

Turn the plugin off: `qryg plugin disable calc`
