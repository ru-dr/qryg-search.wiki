# Units

Convert length, mass, volume, area, time, speed, data, pressure, energy, angle and temperature.

| | |
|---|---|
| Prefix | `conv` (with a space) |
| Without the prefix | Yes |
| Plugin id | `units` |

Write `<amount> <unit> to|in|as <unit>`. `into`, `=` and `->` work too. The space between the number and the unit is optional (`10km to mi`), and the amount can be math (`2*5 km to mi`). `Enter` copies the answer.

## Examples

| Type | What it does |
|---|---|
| `conv 10 km to mi` | Convert, also without the prefix |
| `conv 1 GiB to MB` | Data sizes |
| `conv 72 f to c` | Temperature |
| `conv 5 l in cups` | Volume, area, speed, pressure, energy and more |

Type `conv ` alone to see these in the search bar.

## Units

| Category | Units (and aliases) |
|---|---|
| Length | `mm cm m km in ft yd mi nmi µm nm` (`inch feet mile meter metre`…) |
| Mass | `mg g kg t oz lb st` (`gram kilo pound stone`…) |
| Volume | `ml cl dl l m3 gal qt pt cup floz tbsp tsp` (`liter litre cups`…) |
| Area | `mm2 cm2 m2 km2 ha acre ft2 in2 mi2` (`sqft sqm hectare`…) |
| Time | `ns µs ms s min h d wk mo yr` (`sec hour day week`…) |
| Speed | `m/s km/h mph knot ft/s` (`kmh kph kn`) |
| Data | `bit B KB MB GB TB PB KiB MiB GiB TiB Kb Mb Gb` (case matters: `Mb` is megabits) |
| Pressure | `Pa kPa bar atm psi mmHg` (`torr`) |
| Energy | `J kJ cal kcal Wh kWh eV` |
| Angle | `rad deg grad turn` |
| Temperature | `C F K` (`celsius fahrenheit kelvin`) |

More examples: `100 f in c`, `100 Mb to MB`, `60 mph to km/h`, `2 cups to ml`, `1 kwh to kcal`, `90 deg to rad`.

Both units must be in the same category. The result row shows the conversion and the category, like `5 l = 21.133764 cup · volume`.

## Settings

None.

Turn it off: `qryg plugin disable units`
