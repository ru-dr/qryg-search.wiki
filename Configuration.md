# Configuration

Every setting applies **live**, with no log out needed. Change settings with the [[CLI Reference|yags CLI]] or the [[Preferences Window]].

```bash
yags list            # every setting and its current value
yags set KEY VALUE
yags get KEY
yags reset KEY       # or: yags reset --all
```

## Appearance

| Setting | Default | Values |
|---|---|---|
| `style` | `mac` | `mac`, `powertoys` |
| `theme-preference` | `default` | `default` (follow system), `dark`, `light` |
| `accent-color` | `#0a84ff` | `#rrggbb` |
| `corner-radius` | `26` | 0–40 px (card; bar, rows, preview scale with it) |
| `opacity` | `96` | 50–100 % |
| `font-size` | `20` | 12–32 px |
| `width` | `680` | 400–1200 px (capped at 85% of the screen) |
| `top-offset` | `22` | 5–60 % from the top |
| `max-rows` | `5` | 1–15 per section |
| `placeholder` | `Yags Search` | any text |

## Behaviour

| Setting | Default | Meaning |
|---|---|---|
| `toggle-shortcut` | `<Super>space` | Use `yags shortcut super+space` |
| `disabled-providers` | GNOME Calculator | See [[Search Sources]] (`yags provider`) |
| `currencies` | `USD, EUR, INR, GBP` | Targets for `100 eur` |
| `search-engine` | Google | URL with `%s` |
| `web-shortcuts` | 12 sites | `key\|Name\|url` entries, see [[Web Search]] |
| `terminal` | auto | ptyxis, kgx, gnome-terminal, kitty, alacritty, foot, wezterm, konsole, xterm |
| `shell-preview-commands` | read-only list | See [[Shell]] |
| `exclude-paths` | Go, SDK, Cargo, Rustup | See [[Files]] |

Lists are comma-separated on the command line:

```bash
yags set currencies 'USD, EUR, JPY'
```

## Feature switches

```bash
yags feature                   # list them
yags feature off preview bounce
yags feature on all
```

| Feature | What it controls |
|---|---|
| `top-hit` | Top Hit section |
| `completion` | Inline completion |
| `bar-icon` | Bar icon follows the selection |
| `preview` | Preview pane |
| `filters` | Filter buttons and `Super + 1` to `4` |
| `remember-query` | Remember the last search |
| `bounce` | Spring on open |
| `file-search` | File search |
| `clipboard` | Clipboard filter |
| `file-actions` | `Super + Enter` and `Super + C` |
| `calculator-style` | Answer-first rows for GNOME Calculator |
| `keywords` | [[Prefixes]] |
| `row-actions` | Buttons on the selected row |
| `currency` | Currency conversion (and its network requests) |
| `web-fallback` | "Search the web" row on every search |
| `shell-preview` | Live shell output |

## Where things are stored

| What | Where |
|---|---|
| Settings | dconf, `/org/gnome/shell/extensions/yags/` |
| Bookmarks | `~/.config/yags/bookmarks.json` |
| Generated theme | `~/.cache/yags/custom.css` (rewritten whenever you change a look setting) |
| Currency rates | `~/.cache/yags/rates.json` |
