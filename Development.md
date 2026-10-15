# Development

## Layout

```
extension.js                entry point
prefs.js, prefs/            preferences window (GTK/Adw only), one file per page
stylesheet.css              base styles
schemas/                    GSettings schema (org.gnome.shell.extensions.qryg-search)
metadata.json               UUID qryg-search@ru-dr, shell versions, version
install.sh                  the one-line installer
bin/qryg                    CLI launcher, runs cli/qryg_search
cli/qryg_search/            the qryg CLI (Python)
  main.py                   argument parsing
  commands.py               every subcommand
  plugins.py                plugin list, keywords, settings, new, install, update
  manifest.py               manifest checks (qryg plugin validate)
  runner.py, harness.js     run a plugin outside GNOME Shell (qryg plugin test)
  remote.py                 fetching plugins from git, archives and URLs
  sources.py                search sources (qryg source)
  settings.py               reads and writes GSettings through the schema
  styles.py                 custom styles (qryg style)
  bookmarks.py              bookmark store
  doctor.py                 qryg doctor
  install.py                install, uninstall, settings migration from 1.1
  update.py                 qryg update
  paths.py, system.py, ui.py
lib/app.js                  wires everything together
lib/core/                   config, global shortcut, patcher, generated CSS, user styles, theme, bookmarks, sources
lib/overview/               taking over the Overview search, workspace thumbnail tweaks
lib/results/                result sections, layout and ranking, preview pane, filter scope
lib/launcher/               the window, search bar, keys, filters, completion, row actions, placement
lib/plugins/                the plugin host: manifest checks, usage guide, manager, JS and script providers, api, settings, installer
plugins/                    bundled plugins, one folder each (calc, units, currency, colors, emoji, session, ...)
examples/plugins/           example plugins (hello, emoji, fd-files)
examples/styles/            example styles
scripts/                    release.py, emoji_data.py
tests/                      node tests (*.test.mjs) and Python CLI tests (test_*.py)
docs/PLUGINS.md             the plugin guide
docs/STYLES.md              the style guide
```

## How it works

QryG reuses GNOME Shell's own search. On enable, it moves the Overview's search entry and results view into its own window, and:

- replaces each provider's display with a titled list section (`ResultSection`)
- loads every plugin from `plugins/` and `~/.local/share/qryg-search/plugins/` and registers each one as a search provider, named `qryg-search-<id>`
- wraps `_doProviderSearch` so disabled sources, prefixes and filters skip querying
- orders providers by each plugin's `position` and `priority`: `top`, then apps, then `after-apps`, then GNOME's providers, then `bottom`. A result `score` can lift a strong match above that order

On disable, everything is put back. All plugins are reloaded live when the `plugins-reload` setting changes (`qryg plugin reload` or the Reload button), and one plugin when `plugins-reload-id` is set (`qryg plugin reload ID`).

## Working on it

```bash
git clone https://github.com/ru-dr/qryg-search.git
cd qryg-search
npm install                  # ESLint, for make lint
make link                    # install as a symlink (same as ./bin/qryg install --link)
# edit code, then log out and back in (Wayland can't reload extensions)
```

Style, settings and plugin changes apply live, without a log out. See [[Writing Plugins]] for what reloads and what doesn't. `qryg plugin validate` and `qryg plugin test` check a plugin without GNOME Shell. Testing a JavaScript plugin that way needs `gjs`.

## Make targets

| Target | Does |
|---|---|
| `make check` | `syntax`, `schema`, `lint` and `test` together. Run it before committing |
| `make syntax` | `node --check` on every JS file, `py_compile` on the CLI, scripts and example plugins |
| `make schema` | `glib-compile-schemas --strict --dry-run schemas/` |
| `make lint` | ESLint on `lib`, `plugins`, `prefs`, `examples`, `cli`, `tests` (needs `npm install`) |
| `make test` | `node --test tests/*.test.mjs` and the Python `unittest` suite |
| `make install` | `./bin/qryg install` |
| `make link` | `./bin/qryg install --link` |
| `make zip` | Build `qryg-search@ru-dr.shell-extension.zip` |
| `make clean` | Remove the zip and the compiled schema |

The math engine and the unit tables are pure JS and can be tried with node:

```bash
node -e "import('./lib/plugins/math.js').then(M => console.log(M.evaluate('0xff | 0b1').value))"
```

## Testing without logging out

A nested or headless GNOME Shell can run the extension in isolation:

```bash
dbus-run-session -- gnome-shell --headless --wayland --no-x11 --virtual-monitor 1366x768
```

Use a separate `HOME` and `GSETTINGS_BACKEND=keyfile` so your real session isn't touched.

## CI and releases

- Every push and pull request runs `make check` and builds the extension bundle on GitHub Actions.
- `main` is protected. Changes go through a pull request, CI must pass, and pull requests are squash-merged.
- Release tags (`v*`) can't be moved or deleted.
- Add a line under `## Unreleased` in `CHANGELOG.md` for anything users will notice.
- To release, run `python3 scripts/release.py bump X.Y.Z` on a branch. It moves the `Unreleased` notes into a new section and sets the version in `metadata.json`, `package.json` and the CLI. Merge the pull request, then tag `vX.Y.Z` on `main` and push the tag. The release workflow checks the version, runs `make check`, builds `qryg-search@ru-dr.shell-extension.zip` and publishes a GitHub release with the changelog notes. Tags with a suffix, such as `v2.2.0-beta.1`, become pre-releases, and `qryg update` and the install script skip them.

The full process is in [CONTRIBUTING.md](https://github.com/ru-dr/qryg-search/blob/main/CONTRIBUTING.md).
