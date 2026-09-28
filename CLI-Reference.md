# CLI Reference

`yags` is installed into `~/.local/bin` by `./bin/yags install`. Run it with no arguments for its status and help.

## Status and setup

| Command | Description |
|---|---|
| `yags` / `yags status` | Install state, shortcut, theme, enabled features |
| `yags enable` / `yags disable` | Turn the extension on or off |
| `yags doctor` | Check plocate and index age, the clipboard manager, shortcut conflicts, and extensions that hide Overview search |
| `yags install [--link]` | Install this checkout (`--link` symlinks it for development) |
| `yags uninstall` | Remove the extension (settings are kept) |
| `yags prefs` | Open the preferences window |
| `yags --version` | Print the version |

## Settings

| Command | Description |
|---|---|
| `yags list` (alias `config`) | Every setting with its value (`--features` for switches only) |
| `yags get KEY` | Print one setting |
| `yags set KEY VALUE` | Change a setting. Values are validated against the schema (ranges, `#rrggbb`, choices) |
| `yags reset KEY…` / `yags reset --all` | Restore defaults |

## Shortcuts for common settings

| Command | Description |
|---|---|
| `yags feature [list]` | Feature switches |
| `yags feature on\|off NAME… \| all` | Toggle features |
| `yags provider [list]` (alias `source`) | Search sources and their state |
| `yags provider on\|off NAME… \| all` | Toggle sources (`contacts`, `calendar`, `files`, …) |
| `yags style [mac\|powertoys]` | Show or set the style |
| `yags theme [default\|dark\|light]` | Show or set the theme |
| `yags shortcut [ACCEL]` | Show or set the toggle shortcut (`super+space`, `ctrl+alt+k`, `<Super>space`), and warn about conflicts |
| `yags accent [#rrggbb]` | Show or set the accent colour |
| `yags keywords` | List the [[Prefixes]] |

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
yags provider off contacts calendar weather
yags set search-engine 'https://duckduckgo.com/?q=%s'
yags bookmark add work ~/Projects/work --tag job
yags doctor
```
