# Calculator

The calculator answers as soon as a query looks like math, a conversion or a generator keyword. No prefix is needed: `2^10/3`, `sqrt 2` and `2pi` all work on their own. `=` shows only calculator results, and makes it answer things that don't look like math by themselves, such as `= pi`. `Enter` copies the answer.

Math, units, currency, generators, time and colours are separate plugins (`calc`, `units`, `currency`, `generators`, `time`, `colors`). Each can be turned off with `yags plugin disable NAME`. See [[Plugins]].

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

## Units

Write `<amount> <unit> to|in|as <unit>`. The space between the number and the unit is optional (`10km to mi`).

| Category | Units (and aliases) |
|---|---|
| Length | `mm cm m km in ft yd mi nmi µm nm` (`inch feet mile meter metre`…) |
| Mass | `mg g kg t oz lb st` |
| Volume | `ml cl dl l m3 gal qt pt cup floz tbsp tsp` |
| Area | `mm2 cm2 m2 km2 ha acre ft2 in2 mi2` (`sqft sqm`) |
| Time | `ns µs ms s min h d wk mo yr` |
| Speed | `m/s km/h mph knot ft/s` (`kmh kph`) |
| Data | `bit B KB MB GB TB PB KiB MiB GiB TiB Kb Mb Gb` (case matters: `Mb` is megabits) |
| Pressure | `Pa kPa bar atm psi mmHg` |
| Energy | `J kJ cal kcal Wh kWh eV` |
| Angle | `rad deg grad turn` |
| Temperature | `C F K` (`celsius fahrenheit kelvin`) |

Examples: `10 km to mi`, `100 f in c`, `1 GiB to MB`, `100 Mb to MB`, `60 mph to km/h`, `2 cups to ml`, `1 kwh to kcal`.

## Currency

| Type | Result |
|---|---|
| `50 usd to inr` | `4,796.39 INR`, with the rate and its date |
| `100 eur` | Converted into every currency in your `currencies` list |
| `20$ to €` | The symbols `$ € £ ¥ ₹` work too |

- Rates come from open.er-api.com. They're cached in `~/.cache/yags/plugins/currency/rates.json` and refreshed at most every 12 hours. A failed fetch retries after 10 minutes.
- Set your list: `yags plugin config currency currencies 'USD, EUR, INR'` (or `yags set currencies …`)
- Turn it off (no network requests at all): `yags plugin disable currency`

## Generators

| Type | Result |
|---|---|
| `uuid`, `guid` | A random UUID v4, lowercase and uppercase |
| `md5 text`, `sha1 …`, `sha256 …`, `sha384 …`, `sha512 …` | The hash of the text |
| `base64 hello` | `aGVsbG8=` |
| `base64d aGVsbG8=` | `hello` |
| `url a b&c` | `a%20b%26c` |
| `urldecode a%20b` | `a b` |
| `password`, `password 32` | A random password (default 20 characters) |
| `random`, `random 50`, `random 10 20` | A random whole number |

## Time

| Type | Result |
|---|---|
| `now` (or `time`, `date`, `unix`, `epoch`, `timestamp`) | Local time, ISO 8601 UTC, Unix seconds, Unix milliseconds |
| `1700000000` (10 digits) or `1700000000000` (13 digits) | That timestamp as a date |

## Colours

See [[Colors]].

## GNOME Calculator

GNOME Calculator's own search source is **off by default**, because this plugin covers it. Turn it back on with `yags source on calculator`. Its answers then use the answer-first style too (`yags feature off calculator-style` shows them GNOME's way).
