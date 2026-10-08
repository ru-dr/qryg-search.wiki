# Search Sources

yags searches several **sources**: its own [[Plugins]], plus every app that plugs into GNOME search (apps, Settings, Calendar, Contacts, Weather and so on). Each one can be turned on or off.

```bash
yags source
```

```
  bookmarks   on           Bookmarks
  calc        on           Calculator
  clipboard   on           Clipboard
  colors      on           Colors
  currency    on           Currency
  files       on           Files
  generators  on           Generators
  shell       on           Shell
  time        on           Time
  units       on           Units
  web         on           Web
  windows     on           Windows
  apps        on           Applications and system actions
  calculator  off          org.gnome.Calculator
  calendar    on           org.gnome.Calendar
  contacts    on           org.gnome.Contacts
  nautilus    off (GNOME)  org.gnome.Nautilus
  settings    on           org.gnome.Settings
  weather     on           org.gnome.Weather
  …
```

```bash
yags source off contacts calendar
yags source on contacts
yags source off all
yags source on all
```

`yags provider` is an alias. For yags plugins, `yags plugin enable|disable NAME` does the same thing.

- A source that's off is never queried, which also makes typing faster.
- **"off (GNOME)"** means the source is disabled in GNOME Settings → Search. `yags source on` turns it on in both places.
- GNOME Calculator's source is off by default because the [[Calculator]] plugin replaces it.
- Stored in the `disabled-providers` setting, as desktop IDs, or `yags-ID` for plugins.

## Order

Results appear in this order:
1. Colours, calculator, units, currency, generators and time
2. Apps
3. Bookmarks
4. Windows
5. GNOME's search sources
6. Files
7. Clipboard
8. Shell
9. Web

Plugins choose their place with `position` and `priority` in their manifest (see [[Writing Plugins]]). The first result overall is the **Top Hit**.
