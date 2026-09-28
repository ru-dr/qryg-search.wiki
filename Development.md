# Development

## Layout

```
extension.js                entry point: shortcut, popup lifecycle
prefs.js, prefs/            preferences window (GTK/Adw only)
bin/yags                    Python CLI
schemas/                    GSettings schema
stylesheet.css              base styles (mac and powertoys)
lib/core/
  keybinding.js             global shortcut grab
  customStyle.js            live CSS from look settings
  bookmarks.js              bookmark store, shared by shell and prefs
lib/overview/
  searchStealer.js          takes over the Overview search entry and results
  thumbnails.js             workspace thumbnail tweaks
lib/popup/
  widget/yagsPopup.js       popup actor, open/close
  components/features.js    bar, filters, completion, shortcuts, row actions
  components/macResults.js  result sections, Top Hit, filtering, ordering
  components/previewPane.js preview pane
  components/positioner.js  placement and open animation
  behavior/                 close defense, signals, theme, idle helpers
lib/search/
  fileProvider.js           plocate plus recent and fresh files
  calcProvider.js           calculator, units, currency, generators, colours
  calc/engine.js            expression parser, unit tables (pure JS)
  calc/color.js             colour parsing and conversion (pure JS)
  toolProviders.js          shell, windows, web, bookmarks plugins
  clipboardProvider.js      Copyous history
```

## How it works

yags reuses GNOME Shell's own search. On enable, it moves the Overview's search entry and results view into its popup, and:

- replaces each provider's display with a titled list section (`MacSearchSection`)
- registers its own in-process search providers (calculator, files, shell, …)
- wraps `_doProviderSearch` so disabled sources and prefix modes skip querying
- keeps the web, shell, clipboard and file sources at the end of the order

On disable, everything is put back.

## Working on it

```bash
./bin/yags install --link    # symlink the checkout
# edit code, then log out and back in (Wayland can't reload extensions)
```

Style and settings changes apply live, without a log out.

Before committing:

```bash
for f in $(find lib prefs -name '*.js') extension.js prefs.js; do node --check "$f"; done
glib-compile-schemas --strict schemas/
python3 -m py_compile bin/yags
```

The calculator engine and colour module are pure JS and can be tested with node:

```bash
node -e "import('./lib/search/calc/engine.js').then(E => console.log(E.evaluate('0xff | 0b1').value))"
```

## Testing without logging out

A nested or headless GNOME Shell can run the extension in isolation:

```bash
dbus-run-session -- gnome-shell --headless --wayland --no-x11 --virtual-monitor 1366x768
```

Use a separate `HOME` and `GSETTINGS_BACKEND=keyfile` so your real session isn't touched.
