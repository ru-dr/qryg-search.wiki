# Development

## Layout

```
extension.js                entry point
prefs.js, prefs/            preferences window (GTK/Adw only), one file per page
stylesheet.css              base styles
schemas/                    GSettings schema
bin/yags                    CLI launcher, runs cli/yags
cli/yags/                   the yags CLI (Python)
  commands.py               every subcommand
  plugins.py                plugin list, keywords, settings, new, install
  sources.py                search sources (yags source)
  settings.py               reads and writes GSettings through the schema
  doctor.py                 yags doctor
  bookmarks.py              bookmark store
  install.py                install, uninstall
lib/app.js                  wires everything together
lib/core/                   config, global shortcut, patcher, generated CSS, user styles, theme, bookmarks
lib/overview/               taking over the Overview search, workspace thumbnail tweaks
lib/results/                result sections, layout and ordering, preview pane, filter scope
lib/launcher/               the window, search bar, keys, completion, row actions, placement
lib/plugins/                the plugin host: manifest checks, manager, JS and script providers, api, settings
plugins/                    bundled plugins, one folder each (calc, units, currency, colors, ...)
examples/plugins/           example plugins (hello, emoji)
tests/                      node tests (*.test.mjs) and Python CLI tests (test_*.py)
docs/PLUGINS.md             the plugin guide
```

## How it works

yags reuses GNOME Shell's own search. On enable, it moves the Overview's search entry and results view into its own window, and:

- replaces each provider's display with a titled list section (`ResultSection`)
- loads every plugin from `plugins/` and `~/.local/share/yags/plugins/` and registers each one as a search provider
- wraps `_doProviderSearch` so disabled sources, prefixes and filters skip querying
- orders providers by each plugin's `position` and `priority`: `top`, then apps, then `after-apps`, then GNOME's providers, then `bottom`

On disable, everything is put back. Plugins are reloaded live when the `plugins-reload` setting changes (`yags plugin reload` or the Reload button).

## Working on it

```bash
npm install                  # ESLint, for make lint
make link                    # install as a symlink (same as ./bin/yags install --link)
# edit code, then log out and back in (Wayland can't reload extensions)
```

Style, settings and plugin changes apply live, without a log out. See [[Writing Plugins]] for what reloads and what doesn't.

## Make targets

| Target | Does |
|---|---|
| `make check` | `syntax`, `schema`, `lint` and `test` together. Run it before committing |
| `make syntax` | `node --check` on every JS file, `py_compile` on the CLI |
| `make schema` | `glib-compile-schemas --strict --dry-run schemas/` |
| `make lint` | ESLint on `lib`, `plugins`, `prefs`, `examples`, `tests` (needs `npm install`) |
| `make test` | `node --test tests/*.test.mjs` and the Python `unittest` suite |
| `make install` | `./bin/yags install` |
| `make link` | `./bin/yags install --link` |
| `make zip` | Build `yags@ru-dr.shell-extension.zip` for extensions.gnome.org |
| `make clean` | Remove the zip and the compiled schema |

The calculator engine and colour module are pure JS and can be tried with node:

```bash
node -e "import('./plugins/calc/engine.js').then(E => console.log(E.evaluate('0xff | 0b1').value))"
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
- To release, run `python3 scripts/release.py bump X.Y.Z` on a branch, merge the pull request, then tag `vX.Y.Z` on `main` and push the tag. The release workflow checks the version, builds `yags@ru-dr.shell-extension.zip` and publishes a GitHub release with the changelog notes.

The full process is in [CONTRIBUTING.md](https://github.com/ru-dr/yags/blob/main/CONTRIBUTING.md).
