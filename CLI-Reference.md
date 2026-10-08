# CLI Reference

`yags` is installed into `~/.local/bin` by `./bin/yags install`. Run it with no arguments for its status, and `yags --help` for every command.

## Status and setup

| Command | Description |
|---|---|
| `yags` / `yags status` | Install state, shortcut, theme, enabled features |
| `yags enable` / `yags disable` | Turn the extension on or off |
| `yags doctor` | Check plocate and index age, the clipboard manager, shortcut conflicts, prefixes used by two plugins, and extensions that hide Overview search |
| `yags install [--link]` | Install this checkout (`--link` symlinks it for development) |
| `yags uninstall` | Remove the extension (settings are kept) |
| `yags prefs` | Open the preferences window |
| `yags --version` | Print the version |

## Settings

| Command | Description |
|---|---|
| `yags list` (alias `config`) | Every setting with its value |
| `yags get KEY` | Print one setting |
| `yags set KEY VALUE` | Change a setting. Values are validated against the schema (ranges, `#rrggbb`, choices) |
| `yags reset KEY…` / `yags reset --all` | Restore defaults |

## Shortcuts for common settings

| Command | Description |
|---|---|
| `yags feature [list]` | Interface feature switches |
| `yags feature on\|off NAME… \| all` | Toggle features |
| `yags source [list]` (alias `provider`) | Search sources and plugins, and their state |
| `yags source on\|off NAME… \| all` | Toggle sources (`contacts`, `calendar`, `files`, …) |
| `yags style [list]` | List custom styles and show the active one |
| `yags style use NAME` / `off` | Apply a style, or go back to the built-in look |
| `yags style new NAME [FILE]` | Create a style from the example or from FILE |
| `yags style rm NAME` / `path NAME` / `dir` | Remove a style, or print its path or the styles folder |
| `yags theme [default\|dark\|light]` | Show or set the theme |
| `yags shortcut [ACCEL]` | Show or set the toggle shortcut (`super+space`, `ctrl+alt+k`, `<Super>space`), and warn about conflicts |
| `yags accent [#rrggbb]` | Show or set the accent colour |

## Prefixes

| Command | Description |
|---|---|
| `yags keyword` (alias `keywords`) | List every plugin's prefix and how to type it |
| `yags keyword PLUGIN` | Print one plugin's prefix |
| `yags keyword PLUGIN PREFIX` | Set it. 1 to 12 characters without spaces |
| `yags keyword PLUGIN none` | Remove the prefix |
| `yags keyword PLUGIN default` | Restore the plugin's own prefix |

```
$ yags keyword
  bookmarks   *     *query
  calc        =     =query
  clipboard   clip  clip query
  colors      -     automatic
  currency    -     automatic
  files       f     f query
  generators  -     automatic
  shell       >     >query
  time        -     automatic
  units       -     automatic
  web         ?     ?query
  windows     win   win query
  change one: yags keyword PLUGIN PREFIX   (none removes it, default restores it)
```

See [[Prefixes]].

## Plugins

| Command | Description |
|---|---|
| `yags plugin [list]` (alias `plugins`) | Every plugin: state, type, prefix, bundled or user, name |
| `yags plugin info ID` | Description, prefix, type, position, category, author, state, folder and settings |
| `yags plugin enable ID` / `disable ID` | Turn a plugin on or off |
| `yags plugin config ID` | Show its settings |
| `yags plugin config ID KEY [VALUE]` | Print or change one setting |
| `yags plugin new ID [--type js\|script] [--lang python\|bash]` | Create a plugin in `~/.local/share/yags/plugins/ID` from a template |
| `yags plugin install SOURCE [--link]` | Install from a git URL or a local folder (`--link` symlinks a local folder). Refuses plugins that need a newer plugin API |
| `yags plugin update [ID…]` | Reinstall plugins from where they were installed from. No ID updates them all |
| `yags plugin remove ID` | Remove a user plugin. Bundled plugins can only be disabled |
| `yags plugin reload` | Reload all plugins, without logging out |
| `yags plugin dir` | Print the user plugins folder |

See [[Plugins]] and [[Writing Plugins]].

## Bookmarks

| Command | Description |
|---|---|
| `yags bookmark [list]` (alias `bm`) | List bookmarks |
| `yags bookmark add NAME TARGET [--type T] [--tag X]` | Add or replace one. `TARGET` is a path, URL, `sftp://…`, or `'> command'` |
| `yags bookmark rm NAME…` | Remove bookmarks |
| `yags bookmark path` | Print the bookmarks file path |

## Examples

```bash
yags shortcut super+space
yags style mac
yags accent '#30d158'
yags set corner-radius 18
yags feature off bounce
yags source off contacts calendar weather
yags keyword files /
yags plugin disable currency
yags plugin config web engine 'https://duckduckgo.com/?q=%s'
yags bookmark add work ~/Projects/work --tag job
yags doctor
```
