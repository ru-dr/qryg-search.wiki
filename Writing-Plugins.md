# Writing Plugins

A condensed reference for **Plugin API v1**. The full guide, with more examples, is [docs/PLUGINS.md](https://github.com/ru-dr/yags/blob/main/docs/PLUGINS.md). For using and managing plugins, see [[Plugins]].

## Quick start

```bash
yags plugin new weather                            # JavaScript
yags plugin new notes --type script --lang python  # Python
yags plugin new todo --type script --lang bash     # Bash
```

This creates `~/.local/share/yags/plugins/<id>/` with a manifest and a working starting file, then reloads. After editing, run `yags plugin reload` or press **Reload** in Preferences → Plugins.

Examples in [`examples/plugins`](https://github.com/ru-dr/yags/tree/main/examples/plugins): `hello` (JavaScript: results, copy, an action, a preview, a setting) and `emoji` (Python script, a choice setting, preview details). Install one with `yags plugin install examples/plugins/emoji`.

## How a plugin runs

1. On startup and every reload, yags scans the bundled `plugins/` folder and `~/.local/share/yags/plugins/`. A user plugin with the same `id` as a bundled one replaces it.
2. An invalid manifest is skipped and listed under *Not loaded* in Preferences → Plugins.
3. On every keystroke, each enabled plugin gets a `query`. Slow or stale queries are cancelled.
4. `Enter` or a row button runs the result's effect, or calls your `activate`.

A plugin's results show in normal searches when `global` is true. They always show when its prefix is typed, and when the filter matching its `category` is active.

## manifest.json

```json
{
  "id": "weather",
  "name": "Weather",
  "description": "Current weather for a city.",
  "version": "1.0.0",
  "author": "you",
  "api": 1,
  "type": "js",
  "main": "plugin.js",
  "keyword": "wx",
  "global": false,
  "position": "bottom",
  "priority": 50,
  "category": "general",
  "icon": "weather-few-clouds-symbolic",
  "settings": []
}
```

| Field | Required | Default | Meaning |
|---|---|---|---|
| `id` | yes | — | Lowercase letters, digits and dashes, up to 41 characters. Unique |
| `name` | yes | — | Section title and name in preferences |
| `type` | yes | — | `"js"` or `"script"` |
| `main` | yes* | — | `js`: the module (`.js`). `script`: an executable in the folder |
| `command` | no | — | `script` only: an argv array used instead of `main`, e.g. `["node", "plugin.mjs"]` |
| `api` | no | — | `1` |
| `keyword` | no | none | Default prefix, 1 to 12 characters without spaces |
| `global` | no | `true` | Show results without the prefix. Use `false` for noisy or slow plugins |
| `position` | no | `"bottom"` | `"top"` (above apps), `"after-apps"`, or `"bottom"` (after GNOME's providers) |
| `priority` | no | `50` | Order within a position. Lower comes first |
| `category` | no | `"general"` | `"apps"`, `"files"`, `"actions"`, `"clipboard"` or `"general"`. Ties the plugin to a filter |
| `minQueryLength` | no | `1` | Shortest query sent without the prefix. With the prefix, it is always sent |
| `completion` | no | `true` | Whether the top result's title can be the inline completion |
| `timeout` | no | `1500` | `script` only: time limit per request in ms, 100 to 10000 |
| `persistent` | no | `false` | `script` only: keep one process running (see below) |
| `icon` | no | an add-on icon | Default icon for results and preferences |
| `description`, `version`, `author` | no | — | Shown in preferences and `yags plugin info` |
| `settings` | no | `[]` | See [Settings](#settings) |

\* Script plugins use either `main` or `command`.

## JavaScript plugins

They run inside GNOME Shell as ES modules and can use any GNOME library (`gi://GLib`, `gi://Gio`, `gi://Soup`, …). Export a default class:

```js
export default class Weather {
    constructor(api) {
        this.api = api;
    }

    async query({query, cancellable}) {
        if (!query)
            return [{title: 'Type a city', icon: 'weather-few-clouds-symbolic'}];
        const text = await this._fetch(query, cancellable);
        return [{title: text, subtitle: query, copy: text}];
    }

    activate(result, action) {
        return {copy: result.title};
    }

    available() {
        return true;
    }

    destroy() {
    }
}
```

| Method | Required | Called |
|---|---|---|
| `query(ctx)` | yes | For each search. Returns an array of results, or a Promise of one |
| `activate(result, action)` | no | When a result has no `run` or `activate`. `action` is an action `id` or `null`. Return effects or `null` |
| `available()` | no | Return `false` to hide the plugin's filter button, e.g. when a dependency is missing |
| `destroy()` | no | On reload, disable and logout. Cancel timers and disconnect signals here |

The `query` context:

| Field | Meaning |
|---|---|
| `query` | The text without the prefix, trimmed |
| `raw` | The full text in the bar |
| `forced` | `true` when the plugin's prefix was typed |
| `terms` | The words, as GNOME splits them |
| `filter` | `"apps"`, `"files"`, `"actions"`, `"clipboard"`, or `null` |
| `cancellable` | A `Gio.Cancellable`, cancelled when the query is out of date |

### The `api` object

| Member | Purpose |
|---|---|
| `api.id`, `api.name`, `api.dir` | Plugin id, name and folder |
| `api.settings.get(key)`, `.set(key, value)`, `.all()` | This plugin's settings |
| `api.settings.onChanged(callback)` | Watch settings. Returns a function that stops watching |
| `api.cacheDir`, `api.configDir` | `~/.cache/yags/plugins/<id>` and `~/.config/yags/plugins/<id>`, created on first use |
| `api.copy(text)` | Copy to the clipboard |
| `api.open(target)` | Open a path or URI with its default app |
| `api.spawn(argv, cwd)` | Run a program in the background |
| `api.terminal(command)` | Run a shell command in the user's terminal |
| `api.findTerminal()` | The terminal yags would use |
| `api.notify(title, body)` | Show a notification |
| `api.log(...args)` | Write to the journal, tagged with your id, rate limited |
| `api.refresh()` | Search again with the current text |
| `api.expandPath(path)`, `api.tildify(path)` | Convert between `~/x` and `/home/you/x` |

`query` runs in the GNOME Shell process, so keep it quick: do I/O asynchronously, honour `cancellable`, and cache anything expensive. An exception in `query` is caught and logged, and only empties your section.

## Script plugins

yags runs the plugin once per request as `<main or command> <method>`, where `method` is `query` or `activate`. It writes one line of JSON to stdin and reads one JSON value from stdout.

`query` request:

```json
{"method": "query", "query": "fire", "raw": ": fire", "forced": true, "filter": null, "settings": {"skin-tone": "none"}}
```

Reply with `{"results": [...]}` or a plain array of results.

`activate` request (only when the selected result has no `activate` field):

```json
{"method": "activate", "result": {"title": "…"}, "action": "notify", "settings": {}}
```

Reply with an effects object, or `{}`.

| Environment variable | Value |
|---|---|
| `YAGS_PLUGIN_ID` | The plugin id |
| `YAGS_PLUGIN_DIR` | The plugin folder, also the working directory |
| `YAGS_CACHE_DIR` | `~/.cache/yags/plugins/<id>` |
| `YAGS_CONFIG_DIR` | `~/.config/yags/plugins/<id>` |

Limits:

- the process is killed after `timeout` ms, or when the user keeps typing
- output over 512 KB is rejected
- stderr is discarded, so log to a file
- every keystroke starts a new process, so keep startup fast

```bash
#!/usr/bin/env bash
read -r request
case "$1" in
  query)
    q=$(jq -r .query <<<"$request")
    jq -n --arg q "$q" '{results: [{title: ($q | ascii_upcase), copy: ($q | ascii_upcase)}]}'
    ;;
  *) echo '{}' ;;
esac
```

## Long-running script plugins

With `"persistent": true`, yags runs `<main> serve` once and keeps it running. Each request is one JSON line on stdin with an `id`, and each reply is one JSON line on stdout with the same `id`. Flush after every line.

```
→ {"id": 7, "method": "query", "query": "fire", "settings": {}}
← {"id": 7, "results": [{"title": "🔥 fire", "copy": "🔥"}]}
```

- The process can send `{"method": "refresh"}` to search again, or `{"method": "log", "message": "…"}`.
- yags restarts it when it exits. It gives up after three crashes in a minute, until plugins are reloaded.
- It is stopped on reload, disable and logout.

## Results

Only `title` is required. JavaScript results can use functions where noted. Script results are plain JSON.

| Field | Meaning |
|---|---|
| `title` | The main text. Results without one are dropped |
| `subtitle` | The secondary text |
| `id` | A stable id, which keeps the selection steady as results update |
| `icon` | See [Icons](#icons). Defaults to the manifest icon |
| `copy` | What `Ctrl + Shift + C` copies, and the fallback for `Enter` |
| `activate` | Effects for `Enter` |
| `run` | JavaScript only: a function for `Enter`. Takes precedence over `activate` |
| `actions` | Up to four row buttons |
| `preview` | The preview pane |
| `path` | A file path. Enables *Show in folder* and is the copy fallback |
| `bookmark`, `bookmarkName` | Enables `Ctrl + D` and ☆. The target can be a path, URL or `> command` |
| `kind` | The line under the title in the preview. Defaults to the plugin name |
| `score` | 0 to 100, how good the match is. See Ranking below |

Up to 50 results are kept per query. `Enter` runs the first that exists: `run()`, then `activate` effects, then the plugin's `activate(result, null)`, then copying `copy`. The window closes afterwards.

## Ranking

Sections are ordered by score. A section without scored results uses its base score: `top` plugins 90, apps 80, `after-apps` plugins 70, GNOME providers 50, `bottom` plugins 30. A section with scored results uses its best score, so a strong match from any plugin can become the Top Hit. Without scores, the order is unchanged.

## Effects

Effects describe what should happen, so script plugins can act without any API. Combine as many as you like:

```json
{"copy": "text", "open": "~/Downloads", "exec": ["gnome-text-editor", "notes.txt"], "terminal": "htop", "notify": "Done"}
```

| Key | Does |
|---|---|
| `copy` | Copies the text |
| `open` | Opens a path, `file://`, `https://` or any URI with its default handler |
| `exec` | Runs an argv array in the background, without a shell, from the plugin folder |
| `terminal` | Runs a shell command in the user's terminal |
| `notify` | Shows a notification |

## Actions

Buttons on the selected row, shown before the built-in ones:

```js
actions: [
    {id: 'forecast', label: 'Open forecast', icon: 'go-next-symbolic', open: 'https://wttr.in/paris'},
    {id: 'notify', label: 'Notify me', icon: 'preferences-system-notifications-symbolic'},
]
```

A click runs the first that exists: the action's `run()` (JavaScript only), its own effects, then the plugin's `activate(result, action.id)`.

## Previews

The pane beside the results shows the selected row's `preview`. In JavaScript it can be a function, called only when the row is selected.

```js
preview: {
    title: 'Paris',
    kind: 'Weather',
    icon: 'weather-few-clouds-symbolic',
    image: '~/Pictures/map.png',
    swatches: ['#0a84ff', {color: '#ff375f', label: 'Pink', base: true}],
    code: 'monospace output\nup to 22 lines',
    body: 'A paragraph of text.',
    details: [['Humidity', '64 %'], ['Wind', '12 km/h']],
}
```

All fields are optional. Top to bottom: one visual (`swatches`, up to 8 and clickable to copy, else `image`, else `icon`), then `title`, `kind`, `code`, `body`, and `details` as label and value pairs.

## Icons

Anywhere an icon is accepted:

- a theme icon name: `"weather-few-clouds-symbolic"`
- a file: `"/abs/path.svg"`, `"~/x.png"`, or `"./icon.svg"` (relative to the plugin folder)
- a colour swatch: `{"color": "#ff375f"}`
- an app's icon: `{"app": "org.gnome.Nautilus.desktop"}`
- JavaScript only: a `Gio.Icon` as `{gicon}`, or a function `size => actor`

## Settings

Settings declared in the manifest appear under the plugin in Preferences → Plugins and in `yags plugin config`:

```json
"settings": [
  {"key": "city", "type": "string", "default": "Paris", "title": "Default city"},
  {"key": "units", "type": "choice", "choices": ["metric", "imperial"], "default": "metric", "title": "Units"},
  {"key": "days", "type": "int", "min": 1, "max": 7, "default": 3, "title": "Forecast days"},
  {"key": "alerts", "type": "bool", "default": true, "title": "Show alerts"},
  {"key": "favourites", "type": "strings", "default": [], "title": "Favourite cities"}
]
```

| Field | Meaning |
|---|---|
| `key` | The setting name |
| `type` | `bool`, `int`, `string`, `strings` (a list) or `choice` |
| `default` | The default value |
| `title`, `description` | Labels in preferences |
| `min`, `max` | Limits, for `int` |
| `choices` | The options, for `choice` |

Values are stored for you, and invalid values fall back to `default`. Read them with `api.settings.get(key)`, or from `settings` in each script request.

```bash
yags plugin config weather              # show settings
yags plugin config weather city Berlin  # change one
```

## Prefixes

`keyword` is only a default. Users can change or remove it with `yags keyword weather w`, `yags keyword weather none` and `yags keyword weather default`. Word prefixes need a space after them, symbol prefixes don't, and the longest match wins. Prefer a short word over a symbol: the bundled plugins already use `= > ? *`. See [[Prefixes]].

## Debugging

```bash
journalctl --user -f -o cat | grep yags   # api.log output, load and query errors
yags plugin list                          # state, prefix and folder of every plugin
yags plugin info weather
yags plugin reload
```

- Test a script plugin without yags: `echo '{"query":"paris"}' | ./plugin.py query`.
- A reload loads a fresh copy of your `main` module. Helper modules it imports stay cached until the next login, so keep code you change often in `main`.
- A syntax error in `plugin.js` shows up under *Not loaded* in preferences.

## Sharing a plugin

Put the plugin folder at the root of a git repository. Anyone can then run `yags plugin install https://github.com/you/yags-weather`.

Before publishing, check that:

- `id` is unique and `api` is `1`
- `global` is `false`, unless the plugin is fast and rarely noisy
- network calls are cached and cancellable
- there are no secrets in the repository; use a setting for API keys
- it has a licence, ideally GPL-3.0-or-later like yags

Open an issue on [ru-dr/yags](https://github.com/ru-dr/yags/issues) to have it listed.
