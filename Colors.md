# Colors

Type a colour code and QryG Search shows it in every format with a live swatch.

| | |
|---|---|
| Prefix | `col` (with a space) |
| Without the prefix | Yes, for codes that start with `#`, `rgb(` or `hsl(` |
| Plugin id | `colors` |

| Input | Example |
|---|---|
| Hex | `#f53`, `#ff375f`, `#0a84ff80` (with alpha) |
| Hex without the `#` | `col 0a84ff` (only with the prefix) |
| RGB | `rgb(255, 55, 95)`, `rgb(10 132 255)`, `rgba(0, 0, 0, 0.5)` |
| HSL | `hsl(210, 100%, 52%)`, `hsl(210 100% 52%)`, `hsla(…)` |

## Examples

| Type | What it does |
|---|---|
| `col #0a84ff` | Every format, a spectrum and contrast. `#0a84ff` works without the prefix |
| `col 0a84ff` | Hex without the `#` |
| `col rgb(10 132 255)` | `rgb()` and `rgba()` |
| `col hsl(210 100% 52%)` | `hsl()` and `hsla()` |

Type `col ` alone to see these in the search bar.

## Results

One row per format, each with a swatch icon. `Enter` copies the selected one.

- `HEX`: `#FF375F`
- `RGB`: `rgb(255, 55, 95)`
- `HSL`: `hsl(348, 100%, 61%)`
- `HSV`: `hsv(348, 78%, 100%)`
- `CMYK`: `cmyk(0%, 78%, 63%, 0%)`

## Preview pane

- **Spectrum:** five swatches, two darker shades, the colour itself (outlined), and two lighter tints, each labelled with its hex. **Click a swatch to copy it.**
- **All formats**, as a list.
- **Contrast** on white and on black, with the WCAG grade (`AAA`, `AA`, `AA large` or `fail`).
- **Relative luminance.**

## Settings

None.

Turn it off: `qryg plugin disable colors`
