# Plugins

Every yags feature beyond GNOME's own search is a **plugin**: the calculator, units, currency, colours, generators, time, shell, web, bookmarks, files, windows and clipboard. They ship in the `plugins/` folder of yags, and your own plugins use the same API.

## What comes from GNOME, and what is a plugin

| Comes from GNOME | yags plugins (bundled) |
|---|---|
| Apps, Settings, and app search providers (Calendar, Contacts, Weather, …) | `calc`, `units`, `currency`, `colors`, `generators`, `time`, `shell`, `web`, `bookmarks`, `files`, `windows`, `clipboard` |
| `yags source` lists and toggles them ([[Search Sources]]) | `yags plugin` lists and toggles them |

## What a plugin is

A folder with a `manifest.json` and either:

- a **JavaScript** module, which runs inside GNOME Shell, or
- a **script** in any language (Python, Bash, …) that reads one line of JSON on stdin and prints JSON.

A plugin can return results, a preview, row buttons, and its own settings, which show up in Preferences → Plugins and `yags plugin config` automatically.

Your plugins live in `~/.local/share/yags/plugins/`. A user plugin with the same `id` as a bundled one replaces it.

## Managing plugins

```bash
yags plugin list                     # state, type, prefix and source of every plugin
yags plugin info files               # details and settings
yags plugin disable currency         # turn one off
yags plugin enable currency
yags plugin config web               # show settings
yags plugin config web engine 'https://duckduckgo.com/?q=%s'
yags plugin install https://github.com/you/yags-plugin-x
yags plugin install ./my-plugin --link   # symlink a local folder
yags plugin update                       # update installed plugins from their source
yags plugin remove x                 # user plugins only; bundled ones can be disabled
yags plugin reload                   # pick up changes without logging out
yags plugin dir                      # print the user plugins folder
```

Plugins run with your user permissions. Only install plugins you trust.

In **Preferences → Plugins**, each plugin has an on/off switch, a prefix field and its settings. The page also has **Open** and **Reload** buttons for your plugins folder, and a **Not loaded** section listing plugins with a broken manifest and the reason. See [[Preferences Window]].

## Prefixes

A plugin can have a prefix that limits the search to it. The defaults are `=` calculator, `>` shell, `?` web, `*` bookmarks, `f` files, `win` windows and `clip` clipboard.

- Symbol prefixes need no space (`>ls`). Word prefixes need a space (`f report`).
- The longest matching prefix wins.
- Change one with `yags keyword PLUGIN PREFIX`, remove it with `none`, restore it with `default`.

See [[Prefixes]].

## Writing your own

```bash
yags plugin new weather                            # JavaScript
yags plugin new notes --type script --lang python  # Python
yags plugin new todo --type script --lang bash     # Bash
```

This creates a working plugin in `~/.local/share/yags/plugins/<id>/` and reloads. Its prefix is the first word of the id, so type `weather hi`.

- [[Writing Plugins]] is a condensed reference.
- The full guide is [docs/PLUGINS.md](https://github.com/ru-dr/yags/blob/main/docs/PLUGINS.md).
- Working examples are in [`examples/plugins`](https://github.com/ru-dr/yags/tree/main/examples/plugins): `hello` (JavaScript) and `emoji` (Python).
