# Configuration

Every setting applies **live**, with no log out needed. Change settings with the [[yags CLI|CLI Reference]] or the [[Preferences Window]].

```bash
yags list            # every setting and its current value
yags set KEY VALUE
yags get KEY
yags reset KEY       # or: yags reset --all
```

## Appearance

| Setting | Default | Values |
|---|---|---|
| `style` | empty | Name of a CSS file in `~/.config/yags/styles`, without `.css`. Empty uses the built-in look |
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
| `disabled-providers` | GNOME Calculator | Sources and plugins that are off. See [[Search Sources]] (`yags source`) |
| `keywords` | `{}` | Your prefix changes, as JSON. Use `yags keyword` (see [[Prefixes]]) |
| `plugin-settings` | `{}` | Settings of plugins that don't map to a key below, as JSON. Use `yags plugin config` |

## Plugin settings

These belong to bundled plugins. They can be changed with `yags set`, with `yags plugin config PLUGIN KEY VALUE`, or under the plugin in Preferences → Plugins.

| Setting | Plugin setting | Default | Meaning |
|---|---|---|---|
| `currencies` | `currency currencies` | `USD, EUR, INR, GBP` | Targets for `100 eur` |
| `search-engine` | `web engine` | Google | URL with `%s` |
| `web-shortcuts` | `web shortcuts` | 12 sites | `key\|Name\|url` entries, see [[Web Search]] |
| `feature-web-fallback` | `web fallback` | on | "Search the web" row on every search |
| `terminal` | `shell terminal` | auto | ptyxis, kgx, gnome-terminal, kitty, alacritty, foot, wezterm, konsole, xterm |
| `shell-preview-commands` | `shell preview-commands` | read-only list | See [[Shell]] |
| `feature-shell-preview` | `shell live-preview` | on | Live shell output |
| `exclude-paths` | `files exclude-paths` | Go, SDK, Cargo, Rustup | See [[Files]] |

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
| `file-actions` | `Super + Enter` and `Super + C` |
| `calculator-style` | Answer-first rows for GNOME Calculator |
| `keywords` | [[Prefixes]] |
| `row-actions` | Buttons on the selected row |

File search, clipboard and currency are plugins now, so they are turned off with `yags plugin disable files` (or `clipboard`, `currency`). See [[Plugins]].

## Where things are stored

| What | Where |
|---|---|
| Settings | dconf, `/org/gnome/shell/extensions/yags/` |
| Bookmarks | `~/.config/yags/bookmarks.json` |
| Custom styles | `~/.config/yags/styles/NAME.css` |
| Generated theme | `~/.cache/yags/custom.css` (rewritten whenever you change a look setting or your style) |
| Currency rates | `~/.cache/yags/plugins/currency/rates.json` |
| Your plugins | `~/.local/share/yags/plugins/` |
| Plugin cache and config | `~/.cache/yags/plugins/<id>/`, `~/.config/yags/plugins/<id>/` |
