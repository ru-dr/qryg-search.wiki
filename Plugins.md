# Plugins

Every QryG Search feature beyond GNOME's own search is a **plugin**: the calculator, units, currency, colours, generators, time, session actions, emoji, processes, shell, web, bookmarks, files, windows and clipboard. They ship in the `plugins/` folder of QryG, and your own plugins use the same API.

## What comes from GNOME, and what is a plugin

| Comes from GNOME | QryG plugins (bundled) |
|---|---|
| Apps, Settings, and app search providers (Calendar, Contacts, Weather, …) | `calc`, `units`, `currency`, `colors`, `generators`, `time`, `session`, `emoji`, `processes`, `shell`, `web`, `bookmarks`, `files`, `windows`, `clipboard` |
| `qryg source` lists and toggles them ([[Search Sources]]) | `qryg plugin` lists and toggles them |

## Bundled plugins

Every bundled plugin has a prefix. Most also answer without it, when the query looks like one of theirs.

| Plugin | Prefix | Without the prefix | Page |
|---|---|---|---|
| Calculator (`calc`) | `=` | Yes | [[Calculator]] |
| Units (`units`) | `conv` | Yes | [[Units]] |
| Currency (`currency`) | `fx` | Yes | [[Currency]] |
| Colors (`colors`) | `col` | Yes | [[Colors]] |
| Time (`time`) | `tz` | Yes | [[Time]] |
| Generators (`generators`) | `gen` | Yes | [[Generators]] |
| Session (`session`) | `session` | Yes | [[Session]] |
| Bookmarks (`bookmarks`) | `*` | Yes | [[Bookmarks]] |
| Windows (`windows`) | `win` | Yes | [[Windows]] |
| Files (`files`) | `f` | Yes | [[Files]] |
| Web (`web`) | `?` | Yes | [[Web Search]] |
| Shell (`shell`) | `>` | No | [[Shell]] |
| Emoji (`emoji`) | `:` | No | [[Emoji]] |
| Processes (`processes`) | `kill` | No | [[Processes]] |
| Clipboard (`clipboard`) | `clip` | No | [[Clipboard]] |

## How to use a plugin

Type a plugin's prefix on its own, like `gen ` or `=`, to see what it can do. Its usage examples come first, followed by its results for an empty query, if it has any. A query the plugin has nothing for shows the examples too, with the ones closest to what you typed first.

- `Tab` completes the top example.
- `Enter` fills in the selected one.

The same examples are under **How to use** in **Preferences → Plugins**, and in `qryg plugin info ID`:

```
$ qryg plugin info time
...
  how to use
  tz             The time now in several formats, and your world clocks
  tz tokyo       The time in a city or country. "time tokyo" works without the prefix
  tz utc+5:30    The time at a UTC offset
  tz 1700000000  A Unix timestamp as a date
```

## What a plugin is

A folder with a `manifest.json` and either:

- a **JavaScript** module, which runs inside GNOME Shell, or
- a **script** in any language (Python, Bash, …) that reads one line of JSON on stdin and prints JSON.

A plugin can return results, a preview, row buttons, and its own settings, which show up in Preferences → Plugins and `qryg plugin config` automatically.

Your plugins live in `~/.local/share/qryg-search/plugins/`. A user plugin with the same `id` as a bundled one replaces it.

## Managing plugins

```bash
qryg plugin list                     # state, type, prefix and source of every plugin
qryg plugin info files               # details, settings and how to use it
qryg plugin disable currency         # turn one off
qryg plugin enable currency
qryg plugin config web               # show settings
qryg plugin config web engine 'https://duckduckgo.com/?q=%s'
qryg plugin install https://github.com/you/qryg-search-plugin-x
qryg plugin install https://github.com/you/plugins/tree/main/weather   # or a .zip, or a manifest.json URL
qryg plugin install ./my-plugin --link   # symlink a local folder
qryg plugin update                       # update installed plugins from their source
qryg plugin remove x                 # user plugins only; bundled ones can be disabled
qryg plugin reload                   # pick up changes without logging out
qryg plugin reload weather           # reload one plugin
qryg plugin validate weather         # check a manifest
qryg plugin test weather paris       # run one query outside GNOME Shell
qryg plugin dir                      # print the user plugins folder
```

`qryg plugin install` shows what the plugin is and where it comes from, and asks `Install? [y/N]` before installing. `--yes` skips the question.

Plugins run code on your computer. A JavaScript plugin runs inside GNOME Shell with full access to your session, and a script plugin runs as your user. Only install plugins from sources you trust, and read the code first.

In **Preferences → Plugins**, each plugin has an on/off switch, a prefix field, its settings and its **How to use** examples. The page also has **Open** and **Reload** buttons for your plugins folder, **Install a plugin**, which takes the same links as `qryg plugin install`, and a **Not loaded** section listing plugins with a broken manifest and the reason. See [[Preferences Window]].

## Prefixes

A prefix limits the search to one plugin. The defaults are `=` calculator, `>` shell, `?` web, `*` bookmarks, `:` emoji, `f` files, `win` windows, `clip` clipboard, `kill` processes, `conv` units, `fx` currency, `col` colours, `tz` time, `gen` generators and `session` session.

- Symbol prefixes need no space (`>ls`). Word prefixes need a space (`f report`).
- The longest matching prefix wins.
- Change one with `qryg keyword PLUGIN PREFIX`, remove it with `none`, restore it with `default`.

See [[Prefixes]].

## Writing your own

```bash
qryg plugin new weather                            # JavaScript
qryg plugin new notes --type script --lang python  # Python
qryg plugin new todo --type script --lang bash     # Bash
```

This creates a working plugin in `~/.local/share/qryg-search/plugins/<id>/`, with a starter `examples` list, and reloads. Its prefix is the first word of the id, so type `weather hi`.

Every manifest needs a `keyword` (the prefix) and `examples` (the usage guide). A plugin without them is not loaded. `qryg plugin validate` names what is missing.

- [[Writing Plugins]] is a condensed reference.
- The full guide is [docs/PLUGINS.md](https://github.com/ru-dr/qryg-search/blob/main/docs/PLUGINS.md).
- Working examples are in [`examples/plugins`](https://github.com/ru-dr/qryg-search/tree/main/examples/plugins): `hello` (JavaScript), `emoji` (Python) and `fd-files` (Python).
