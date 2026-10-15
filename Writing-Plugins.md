# Writing Plugins

A condensed reference for **Plugin API v1**. The full guide, with more examples, is [docs/PLUGINS.md](https://github.com/ru-dr/qryg-search/blob/main/docs/PLUGINS.md). For using and managing plugins, see [[Plugins]].

> [!IMPORTANT]
> **Breaking change in 2.0:** `keyword` and `examples` are required in `manifest.json`. `examples` is a list of `["what to type", "what it does"]` pairs. A plugin without them is not loaded, shows under *Not loaded* in Preferences → Plugins, and can't be installed. `qryg plugin validate` names what is missing. See [Usage guide](#usage-guide).

## Quick start

```bash
qryg plugin new weather                            # JavaScript
qryg plugin new notes --type script --lang python  # Python
qryg plugin new todo --type script --lang bash     # Bash
```

This creates `~/.local/share/qryg-search/plugins/<id>/` with a manifest and a working starting file, then reloads plugins. Open QryG and type the prefix (by default the first word of the id, for example `weather hi`). Replace the starter `examples` in the manifest with your own.

After editing, run `qryg plugin reload` or press **Reload** in Preferences → Plugins. You don't need to log out, even for JavaScript.

Examples in [`examples/plugins`](https://github.com/ru-dr/qryg-search/tree/main/examples/plugins):

| Example | Type | Shows |
|---|---|---|
| `hello` | JavaScript | Results, copy, a custom action button, a preview, a setting |
| `emoji` | Python script | The script protocol, a choice setting, preview details. It has the same id as the bundled emoji plugin, so it replaces it when installed |
| `fd-files` | Python script | Another file search backend, using `fd` and falling back to `find`. Change its id to `files` to replace the bundled one |

Install one with `qryg plugin install examples/plugins/emoji`.

## How a plugin runs

1. At startup and on every reload, QryG scans the bundled `plugins/` folder and `~/.local/share/qryg-search/plugins/`. A user plugin with the same `id` as a bundled one replaces it.
2. Each folder needs a `manifest.json`. An invalid manifest is skipped and listed under *Not loaded* in Preferences → Plugins, with the reason.
3. For every keystroke, each enabled plugin gets a `query`. Stale queries are cancelled, and a query that takes longer than the manifest `timeout` is cancelled and counted as an error.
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
  "minQueryLength": 1,
  "completion": true,
  "timeout": 1500,
  "examples": [
    ["paris", "The weather in Paris"],
    ["", "The weather where you are"]
  ],
  "settings": []
}
```

| Field | Required | Default | Meaning |
|---|---|---|---|
| `id` | yes | — | Lowercase letters, digits and dashes, up to 41 characters. Unique |
| `name` | yes | — | Section title and name in preferences |
| `type` | yes | — | `"js"` or `"script"` |
| `main` | yes* | — | `js`: the module (`.js`). `script`: an executable in the folder (`chmod +x`) |
| `command` | no | — | `script` only: an argv array used instead of `main`, e.g. `["node", "plugin.mjs"]` |
| `keyword` | **yes** | — | The default prefix, 1 to 12 characters without spaces. See [Prefixes](#prefixes) |
| `examples` | **yes** | — | The usage guide: 1 to 10 `["what to type", "what it does"]` pairs. See [Usage guide](#usage-guide) |
| `api` | no | `1` | The API version it was written for. QryG refuses plugins that need a newer API |
| `global` | no | `true` | Show results without the prefix. Use `false` for noisy or slow plugins |
| `position` | no | `"bottom"` | `"top"` (above apps), `"after-apps"`, or `"bottom"` (after GNOME's providers) |
| `priority` | no | `50` | Order within a position. Lower comes first |
| `category` | no | `"general"` | `"apps"`, `"files"`, `"actions"`, `"clipboard"` or `"general"`. Ties the plugin to a filter |
| `minQueryLength` | no | `1` | Shortest query sent without the prefix. With the prefix, it is always sent, even when empty |
| `completion` | no | `true` | Whether the top result's title can be the inline completion |
| `timeout` | no | `1500` | Time limit in ms for each query and each script request, 100 to 10000 |
| `persistent` | no | `false` | `script` only: keep one process running (see below) |
| `startupTimeout` | no | `5000` | Persistent `script` only: extra ms allowed while the process starts, 0 to 30000 |
| `toggle` | no | — | Bundled plugins only: a QryG boolean setting that also turns the plugin on and off. Ignored for installed plugins |
| `icon` | no | an add-on icon | Default icon for results and preferences |
| `description`, `version`, `author` | no | — | Shown in preferences and `qryg plugin info` |
| `settings` | no | `[]` | See [Settings](#settings) |
| `files` | no | `[]` | Other files the plugin needs, relative to the manifest. Only used when installing from a `manifest.json` URL |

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
| `enable()` | no | After loading when the plugin is on, and whenever the user turns it back on |
| `disable()` | no | When the user turns the plugin off. It stays loaded, so free anything heavy here and restore it in `enable()` |
| `destroy()` | no | On reload, when the extension is disabled, and at logout. Cancel timers and disconnect signals here. `disable()` is not called first |

The `query` context:

| Field | Meaning |
|---|---|
| `query` | The text without the prefix, trimmed |
| `raw` | The full text in the bar |
| `forced` | `true` when the plugin's prefix was typed |
| `terms` | The words, as GNOME splits them |
| `filter` | `"apps"`, `"files"`, `"actions"`, `"clipboard"`, or `null` |
| `cancellable` | A `Gio.Cancellable`, cancelled when the query is out of date or runs past `timeout` |

### The `api` object

| Member | Purpose |
|---|---|
| `api.id`, `api.name`, `api.dir` | Plugin id, name and folder |
| `api.settings.get(key)`, `.set(key, value)`, `.all()` | This plugin's settings |
| `api.settings.onChanged(callback)` | Watch settings. `callback(keys)` gets the changed keys. Returns a function that stops watching |
| `api.cacheDir`, `api.configDir` | `~/.cache/qryg-search/plugins/<id>` and `~/.config/qryg-search/plugins/<id>`, created on first use |
| `api.copy(text)` | Copy to the clipboard |
| `api.open(target)` | Open a path or URI with its default app |
| `api.spawn(argv, cwd)` | Run a program in the background |
| `api.terminal(command)` | Run a shell command in the user's terminal |
| `api.findTerminal()` | The terminal QryG would use |
| `api.notify(title, body)` | Show a notification |
| `api.log(...args)` | Write to the journal, tagged with your id, rate limited |
| `api.refresh()` | Search again with the current text |
| `api.expandPath(path)`, `api.tildify(path)` | Convert between `~/x` and `/home/you/x` |
| `api.timeout(ms, fn)` | Run `fn` after `ms`. Return `true` from `fn` to repeat. Returns a cancel function |
| `api.idle(fn)` | Run `fn` when GNOME Shell is idle. Return `true` to repeat. Returns a cancel function |
| `api.connect(object, signal, fn)` | Connect to a GObject signal. Returns a disconnect function |
| `api.fetchJson(url, {cancellable, ttl, headers})` | Fetch and parse JSON over HTTP. `ttl` caches the reply in `api.cacheDir` for that many seconds |
| `api.match(text, query)` | Fuzzy match score from 0 to 100, or `null`. Use it as a result's `score` |
| `api.matchWords(fields, query)` | Like `api.match`, but every word of `query` must appear somewhere in `fields` (a string or an array of strings), in any order |
| `api.readText(path, cancellable)` | A Promise of a file's text, or `''` when it can't be read |
| `api.copyRow(title, subtitle, icon, extra)` | A result that copies `extra.copy`, or else `title`, on Enter. Other fields of `extra`, such as `preview` or `score`, are added to it |
| `api.warningRow(title, subtitle)` | A result with a warning icon, for input the plugin can't use |

Timers, idle callbacks, signal connections, settings watches and running `fetchJson` requests made through `api` are cleaned up when the plugin is destroyed.

`query` runs in the GNOME Shell process, so keep it quick: do I/O asynchronously, honour `cancellable`, and cache anything expensive. An exception in `query`, or a query that runs past `timeout`, is caught and logged, and only empties your section.

## Script plugins

QryG runs the plugin once per request as `<main or command> <method>`, where `method` is `query` or `activate`. It writes one line of JSON to stdin and reads one JSON value from stdout.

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
| `QRYG_SEARCH_PLUGIN_ID` | The plugin id |
| `QRYG_SEARCH_PLUGIN_DIR` | The plugin folder, also the working directory |
| `QRYG_SEARCH_CACHE_DIR` | `~/.cache/qryg-search/plugins/<id>`, created before the script starts |
| `QRYG_SEARCH_CONFIG_DIR` | `~/.config/qryg-search/plugins/<id>`, created before the script starts |

Limits:

- the process is killed after `timeout` ms, or when the user keeps typing
- output over 512 KB is rejected
- a non-zero exit status is an error, reported with the last line of stderr; otherwise stderr is discarded, so log to a file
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

With `"persistent": true`, QryG runs `<main or command> serve` once, the first time it is needed, and keeps it running. Each request is one JSON line on stdin with an `id`, and each reply is one JSON line on stdout with the same `id`. Flush after every line.

```
→ {"id": 7, "method": "query", "query": "fire", "raw": ": fire", "forced": true, "filter": null, "settings": {}}
← {"id": 7, "results": [{"title": "🔥 fire", "copy": "🔥"}]}
```

- Replies can arrive in any order; QryG matches them by `id`.
- The process can send `{"method": "refresh"}` to search again, `{"method": "log", "message": "…"}`, `{"method": "ready"}` when startup is done, or `{"method": "error", "message": "…"}`, which shows under the plugin in preferences.
- Until the first line, requests get `timeout` plus `startupTimeout` ms.
- QryG restarts the process on the next request when it exits, and ends it when three requests in a row go unanswered. After three crashes or restarts within a minute it stops trying until plugins are reloaded.
- It is stopped on reload, when the plugin is disabled, and at logout.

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
| `score` | 0 to 100, how good the match is. See [Ranking](#ranking) |

Up to 50 results are kept per query. `Enter` runs the first that exists: `run()`, then `activate` effects, then the plugin's `activate(result, null)` when it returns an effect, then copying `copy` (or `path`). The window closes afterwards.

## Ranking

Sections are ordered by score. A section without scored results uses its base score: `top` plugins 90, apps 80, `after-apps` plugins 70, GNOME providers 50, `bottom` plugins 30. A section with scored results uses its best score, so a strong match from any plugin can become the Top Hit. Without scores, the order is unchanged. Give honest scores: 90 and up for an exact match, 60 to 89 for a strong one, 30 to 59 for a partial one.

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
| `terminal` | Runs a shell command in the user's terminal, from the home folder |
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
    examples: [['paris', 'The weather in Paris']],
    current: 'paris',
}
```

All fields are optional. Top to bottom: one visual (`swatches`, up to 8 and clickable to copy, else `image`, else `icon`), then `title`, `kind`, `code`, `body`, `details` as label and value pairs, and `examples` as `["what to type", "what it does"]` pairs, each in its own block. The example whose first text equals `current` is highlighted. QryG uses `examples` for the usage guide.

## Icons

Anywhere an icon is accepted:

- a theme icon name: `"weather-few-clouds-symbolic"`
- a file: `"/abs/path.svg"`, `"~/x.png"`, or `"./icon.svg"` (relative to the plugin folder)
- a colour swatch: `{"color": "#ff375f"}`
- an app's icon: `{"app": "org.gnome.Nautilus.desktop"}`
- JavaScript only: a `Gio.Icon` as `{gicon}`, or a function `size => actor`

## Settings

Settings declared in the manifest appear under the plugin in Preferences → Plugins and in `qryg plugin config`:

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

Values are stored for you, and invalid values (including an `int` outside `min` and `max`) fall back to `default`. Read them with `api.settings.get(key)`, or from `settings` in each script request. Bundled plugins can also tie a setting to a QryG setting with `gsetting`; like `toggle`, this is ignored for installed plugins.

```bash
qryg plugin config weather              # show settings
qryg plugin config weather city Berlin  # change one
```

The CLI refuses values that would fall back: a number outside the limits, a choice that isn't listed, or a `bool` that isn't a word like `on`, `off`, `true` or `false`.

## Prefixes

Every plugin needs a `keyword`. It is only a default: users can change or remove it with `qryg keyword weather w`, `qryg keyword weather none` and `qryg keyword weather default`. A prefix that starts with a letter or digit needs a space after it (`wx paris`), a symbol prefix doesn't (`~paris`), and the longest match wins. `qryg doctor` reports prefixes used by two plugins.

Prefer a short word over a symbol: the bundled plugins already use `= > ? * :`. Avoid a word that starts app names, because a word prefix followed by a space hides every other result. See [[Prefixes]].

## Usage guide

Every plugin needs `examples`: 1 to 10 pairs of what to type and what it does.

```json
"examples": [
  ["paris", "The weather in Paris"],
  ["", "The weather where you are"]
]
```

- The first text is what to type **after** the prefix. Leave the prefix out: QryG adds the user's current one, so `paris` shows as `wx paris`. An empty text means the prefix alone.
- The second is one short sentence.
- Put the most useful first, and make each one work: `qryg plugin test weather paris` runs it.

The guide shows in three places:

- **The search bar.** The prefix alone (like `wx ` or `=`) shows the examples first, then your results for an empty query. So does a query your plugin has no results for, or one that fails. `Tab` completes the top example and `Enter` fills in the selected one.
- **Preferences → Plugins**, under *How to use* on the plugin's row.
- **`qryg plugin info ID`**, under *how to use*.

## Debugging

```bash
journalctl --user -f -o cat | grep qryg-search    # api.log output, load and query errors
qryg plugin list                                  # state, prefix and folder of every plugin
qryg plugin info weather                          # prefix, state, folder, settings and usage guide
qryg plugin validate weather                      # check the manifest, by id or folder
qryg plugin test weather paris                    # run one query and print the results
qryg plugin test weather paris --activate 1       # also show what Enter on result 1 does
qryg plugin reload weather                        # reload one plugin
qryg plugin reload                                # reload every plugin
qryg plugin dir                                   # print the user plugins folder
```

- `plugin validate` prints the problems that stop a plugin loading, such as a missing `keyword` or `examples`, and warnings for unknown fields and values that fall back to a default.
- `plugin test` runs the query outside GNOME Shell, as if the prefix was typed. Script plugins run exactly as QryG runs them. JavaScript plugins run under `gjs` with a stand-in `api`, so effects and calls like `api.copy` are printed, not performed. A plugin that imports GNOME Shell modules can only be tested in GNOME Shell.
- Test a script plugin by hand: `echo '{"query":"paris"}' | ./plugin.py query`.
- A reload loads a fresh copy of your `main` module. Helper modules it imports stay cached until the next login, so keep code you change often in `main`.
- A syntax error in `plugin.js`, or an exception in your constructor, shows up under *Not loaded* in preferences. Errors and timeouts while running show as a warning on the plugin, with the last error.

## Sharing and installing

> [!WARNING]
> Plugins run code on your computer. A JavaScript plugin runs inside GNOME Shell with full access to your session; a script plugin runs as your user. Only install plugins from sources you trust, and read the code first. See [[Privacy and Security]].

`qryg plugin install` works out what a source is from its shape:

| Source | Example | What QryG does |
|---|---|---|
| A local folder | `./weather` | Copies it. `--link` symlinks it instead, for development |
| A git repository | `https://github.com/you/qryg-search-weather`, `git@github.com:you/weather.git` | Shallow clone of the default branch |
| A folder in a repository | `https://github.com/you/plugins/tree/main/weather` | Fetches only that folder. GitHub, Codeberg and GitLab folder links work |
| An archive | `.zip`, `.tar.gz`, `.tgz`, `.tar.xz` URL | Downloads and unpacks it. The plugin can be at the top or in one top-level folder |
| A `manifest.json` URL | `https://raw.githubusercontent.com/you/plugins/main/weather/manifest.json` | Downloads the manifest, then `main` and every path in `files` |

```bash
qryg plugin install https://github.com/you/qryg-search-weather
qryg plugin install https://github.com/you/plugins/tree/main/weather
qryg plugin install ./my-local-folder --link    # symlink, for development
qryg plugin update                              # update every plugin with a recorded source
qryg plugin update weather
qryg plugin remove weather
```

If a repository has no `manifest.json` at its root, QryG looks one level down and in `plugins/`. If it finds several plugins, it lists them and asks for the URL of one folder.

Before anything is written, QryG checks the manifest and shows what it is about to install: name, id, version, author, what the plugin type can do, the source, the target folder and any plugin it replaces, followed by the warning above. It then asks `Install? [y/N]`. `--yes` (`-y`) skips the question, and is required without a terminal. A failed install leaves the old plugin as it was.

Whatever the source, **a plugin with a link that leads outside its folder is refused**. Archives are also checked for absolute paths and `..`, and are limited to 50 MB. Downloads time out after 30 seconds.

**Preferences → Plugins → Install a plugin** takes the same sources and shows the same summary. It needs `git` for repositories, `tar` for `.tar.*` archives and `unzip` for `.zip` archives.

Before publishing, check that:

- the manifest has a `keyword` and `examples`, and `qryg plugin validate` is clean
- `id` is unique and `api` is `1`
- `version` goes up with every release, so `qryg plugin update` can report it
- if you share a `manifest.json` link, `files` lists every file besides `main`
- `global` is `false`, unless the plugin is fast and rarely noisy
- network calls are cached and cancellable
- there are no secrets in the repository; use a setting for API keys
- it has a licence, ideally GPL-3.0-or-later like QryG

Open an issue on [ru-dr/qryg-search](https://github.com/ru-dr/qryg-search/issues) to have your plugin listed.
