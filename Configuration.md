# Configuration

Every setting applies **live**, with no log out needed. Change settings with the [[qryg CLI|CLI Reference]] or the [[Preferences Window]].

```bash
qryg list            # every setting, its current value and what it does
qryg set KEY VALUE
qryg get KEY
qryg reset KEY       # or: qryg reset --all
```

Settings live in the GSettings schema `org.gnome.shell.extensions.qryg-search`. `qryg set` checks values against the schema (ranges, `#rrggbb`, choices).

## Appearance

| Setting | Default | Values |
|---|---|---|
| `style` | empty | Name of a CSS file in `~/.config/qryg-search/styles`, without `.css`. Empty uses the built-in look. See [[Look and Feel]] |
| `theme-preference` | `default` | `default` (follow system), `dark`, `light` |
| `accent-color` | `#0a84ff` | `#rrggbb` |
| `corner-radius` | `26` | 0–40 px (card; bar, rows, preview scale with it) |
| `opacity` | `96` | 50–100 % |
| `font-size` | `20` | 12–32 px (bar; rows, headers and the preview scale with it) |
| `width` | `680` | 400–1200 px (capped at 85% of the screen) |
| `top-offset` | `22` | 5–60 % from the top |
| `max-rows` | `5` | 1–15 per section |
| `placeholder` | `QryG Search` | any text |

## Behaviour

| Setting | Default | Meaning |
|---|---|---|
| `toggle-shortcut` | `<Super>space` | Use `qryg shortcut super+space` |
| `disabled-providers` | GNOME Calculator | Sources and plugins that are off. See [[Search Sources]] (`qryg source`) and [[Plugins]] (`qryg plugin disable`) |
| `keywords` | `{}` | Your prefix changes, as JSON. Use `qryg keyword` (see [[Prefixes]]) |
| `result-priority` | `apps, actions, files, general, clipboard` | Which kinds of result come first and give the Top Hit. See [[Search Sources#order]] |
| `plugin-settings` | `{}` | Settings of plugins that don't map to a key below, as JSON. Use `qryg plugin config` |

The schema also has `plugins-reload`, `plugins-reload-id` and `plugin-status`. QryG uses them to reload plugins and report plugin errors, so leave them to `qryg plugin reload` and the extension.

## Plugin settings

These belong to bundled plugins. They can be changed with `qryg plugin config PLUGIN KEY VALUE`, or under the plugin in Preferences → Plugins. The ones with a setting name can also be changed with `qryg set`.

| Setting | Plugin setting | Default | Meaning |
|---|---|---|---|
| `currencies` | `currency currencies` | `USD, EUR, INR, GBP` | Targets for an amount typed without "to", like `100 eur`. See [[Currency]] |
| `search-engine` | `web engine` | Google | URL with `%s` |
| `web-shortcuts` | `web shortcuts` | 12 sites | `key\|Name\|url` entries, see [[Web Search]] |
| `feature-web-fallback` | `web fallback` | on | "Search the web" row on every search |
| `terminal` | `shell terminal` | auto | Empty picks the first installed of ptyxis, kgx, gnome-terminal, kitty, alacritty, foot, wezterm, konsole, xterm |
| `shell-preview-commands` | `shell preview-commands` | read-only list | See [[Shell]] |
| `feature-shell-preview` | `shell live-preview` | on | Live shell output |
| `exclude-paths` | `files exclude-paths` | Go, SDK, Cargo, Rustup | See [[Files]] |
| — | `time clocks` | none | World clocks shown with `time`, like `Tokyo, Europe/Berlin, UTC+5:30`. See [[Time]] |
| — | `emoji skin-tone` | `none` | `none`, `light`, `medium-light`, `medium`, `medium-dark`, `dark`. See [[Emoji]] |

Lists are comma-separated on the command line:

```bash
qryg set currencies 'USD, EUR, JPY'
qryg plugin config time clocks 'Tokyo, Europe/Berlin'
```

## Feature switches

```bash
qryg feature                   # list them
qryg feature off preview bounce
qryg feature on all
```

| Feature | What it controls |
|---|---|
| `top-hit` | Top Hit section |
| `completion` | Inline completion |
| `bar-icon` | Bar icon follows the selection |
| `preview` | Preview pane |
| `filters` | Filter buttons, `Super + 1` to `4` and `Ctrl + Tab` |
| `remember-query` | Remember the last search |
| `bounce` | Spring on open |
| `file-actions` | `Super + Enter` and `Super + C` |
| `calculator-style` | Answer-first rows for GNOME Calculator |
| `keywords` | [[Prefixes]] |
| `row-actions` | Buttons on the selected row |

File search, clipboard and currency are plugins, so they are turned off with `qryg plugin disable files` (or `clipboard`, `currency`). See [[Plugins]].

## Where things are stored

| What | Where |
|---|---|
| Settings | dconf, `/org/gnome/shell/extensions/qryg-search/` |
| Bookmarks | `~/.config/qryg-search/bookmarks.json` |
| Custom styles | `~/.config/qryg-search/styles/NAME.css` |
| Generated theme | `~/.cache/qryg-search/custom.css` (rewritten whenever you change a look setting or your style) |
| Currency rates | `~/.cache/qryg-search/plugins/currency/` |
| Your plugins | `~/.local/share/qryg-search/plugins/` |
| Plugin cache and config | `~/.cache/qryg-search/plugins/<id>/`, `~/.config/qryg-search/plugins/<id>/` |
| Install script checkout | `~/.local/share/qryg-search/src` |
| The extension | `~/.local/share/gnome-shell/extensions/qryg-search@ru-dr` |
| The `qryg` command | `~/.local/bin/qryg`, a link into the checkout |

These follow `XDG_CONFIG_HOME`, `XDG_DATA_HOME` and `XDG_CACHE_HOME` if you set them.
