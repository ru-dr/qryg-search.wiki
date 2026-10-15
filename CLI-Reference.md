# CLI Reference

`qryg` is linked into `~/.local/bin` by the install script or `./bin/qryg install`. Run it with no arguments for its status followed by the list of commands, and `qryg COMMAND --help` for one command's options.

## Status and setup

| Command | Description |
|---|---|
| `qryg` / `qryg status` | Version, install path, state, shortcut, style and theme, and the plugins that are on |
| `qryg enable` / `qryg disable` | Turn the extension on or off |
| `qryg doctor` | Check the extension state, plocate and index age, the clipboard manager, shortcut conflicts, prefixes used by two plugins, a missing custom style, and extensions that hide Overview search |
| `qryg install [--link]` | Install the checkout `qryg` runs from (`--link` symlinks it for development). Copies QryG 1.1 settings over once |
| `qryg update` | Fetch from GitHub and install the newest release, or the newest commit when the checkout follows a branch. Then log out and back in |
| `qryg update --check` | Only say whether an update is available |
| `qryg uninstall` | Remove the extension and the `qryg` link (settings are kept) |
| `qryg prefs` | Open the preferences window |
| `qryg --version` | Print the version |

`qryg update` needs a git checkout, as the install script sets up in `~/.local/share/qryg-search/src`, and refuses to run if it has local changes. See [[Installation]].

## Settings

| Command | Description |
|---|---|
| `qryg list` (alias `config`) | Every setting with its value |
| `qryg get KEY` | Print one setting |
| `qryg set KEY VALUE` | Change a setting. Values are validated against the schema (ranges, `#rrggbb`, choices) |
| `qryg reset KEY…` / `qryg reset --all` | Restore defaults |

## Shortcuts for common settings

| Command | Description |
|---|---|
| `qryg feature [list]` | Interface feature switches |
| `qryg feature on\|off NAME… \| all` | Toggle features |
| `qryg source [list]` (alias `provider`) | Search sources and plugins, and their state |
| `qryg source on\|off NAME… \| all` | Toggle sources (`contacts`, `calendar`, `files`, …) |
| `qryg style [list]` | List custom styles and show the active one |
| `qryg style use NAME` / `off` | Apply a style, or go back to the built-in look |
| `qryg style new NAME [FILE]` | Create a style from the example or from FILE |
| `qryg style rm NAME` / `path NAME` / `dir` | Remove a style, or print its path or the styles folder |
| `qryg theme [default\|dark\|light]` | Show or set the theme |
| `qryg shortcut [ACCEL]` | Show or set the toggle shortcut (`super+space`, `ctrl+alt+k`, `<Super>space`), and warn about conflicts |
| `qryg accent [#rrggbb]` | Show or set the accent colour |

## Prefixes

| Command | Description |
|---|---|
| `qryg keyword` (alias `keywords`) | List every plugin's prefix and how to type it |
| `qryg keyword PLUGIN` | Print one plugin's prefix |
| `qryg keyword PLUGIN PREFIX` | Set it. 1 to 12 characters without spaces |
| `qryg keyword PLUGIN none` | Remove the prefix |
| `qryg keyword PLUGIN default` | Restore the plugin's own prefix |

```
$ qryg keyword
  bookmarks   *        *query
  calc        =        =query
  clipboard   clip     clip query
  colors      col      col query
  currency    fx       fx query
  emoji       :        :query
  files       f        f query
  generators  gen      gen query
  processes   kill     kill query
  session     session  session query
  shell       >        >query
  time        tz       tz query
  units       conv     conv query
  web         ?        ?query
  windows     win      win query
  change one: qryg keyword PLUGIN PREFIX   (none removes it, default restores it)
```

A plugin whose prefix you removed shows `automatic`, and a plugin that is off shows `(off)`. See [[Prefixes]].

## Plugins

| Command | Description |
|---|---|
| `qryg plugin [list]` (alias `plugins`) | Every plugin: state, type, prefix, bundled or user, name |
| `qryg plugin info ID` | Name, version, description, prefix, type, position, category, author, API, state, folder, settings, and its usage examples under *how to use* |
| `qryg plugin enable ID` / `disable ID` | Turn a plugin on or off |
| `qryg plugin config ID` | Show its info and settings |
| `qryg plugin config ID KEY [VALUE]` | Print or change one setting |
| `qryg plugin new ID [--type js\|script] [--lang python\|bash]` | Create a plugin in `~/.local/share/qryg-search/plugins/ID` from a template, with starter usage examples |
| `qryg plugin install SOURCE [--link] [-y]` | Install from a local folder, a git repository, a repository folder URL (`…/tree/main/plugins/name`), a `.zip`, `.tar.gz`, `.tgz` or `.tar.xz` URL, or a `manifest.json` URL. It shows what the plugin is and where it comes from, then asks `Install? [y/N]`. `--yes` skips the question, `--link` symlinks a local folder. Refuses plugins that need a newer plugin API or have no prefix and usage examples |
| `qryg plugin update [ID…]` | Reinstall plugins from where they were installed from. No ID updates every one with a recorded source |
| `qryg plugin remove ID` | Remove a user plugin. Bundled plugins can only be disabled |
| `qryg plugin reload [ID]` | Reload every plugin, or just one, without logging out |
| `qryg plugin validate ID\|PATH` | Check a manifest, by id or folder, and name anything missing or unknown |
| `qryg plugin test ID\|PATH QUERY [--activate N]` | Run one query outside GNOME Shell and print the results and timing. `--activate N` also shows what `Enter` on result N would do. JavaScript plugins need `gjs` |
| `qryg plugin dir` | Print the user plugins folder |

See [[Plugins]] and [[Writing Plugins]].

## Bookmarks

| Command | Description |
|---|---|
| `qryg bookmark [list]` (alias `bm`) | List bookmarks |
| `qryg bookmark add NAME TARGET [--type T] [--tag X]` | Add or replace one. `TARGET` is a path, URL, `sftp://…`, or `'> command'`. `--type` is `file`, `folder`, `site`, `location` or `command`, and is worked out from the target if left out |
| `qryg bookmark rm NAME…` | Remove bookmarks |
| `qryg bookmark path` | Print the bookmarks file path |

See [[Bookmarks]].

## Examples

```bash
qryg shortcut super+space
qryg style use mine
qryg accent '#30d158'
qryg set corner-radius 18
qryg feature off bounce
qryg source off contacts calendar weather
qryg keyword files /
qryg plugin disable currency
qryg plugin config web engine 'https://duckduckgo.com/?q=%s'
qryg plugin test calc '2^10'
qryg bookmark add work ~/Projects/work --tag job
qryg update --check
qryg doctor
```
