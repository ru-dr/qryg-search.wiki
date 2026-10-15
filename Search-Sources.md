# Search Sources

QryG Search searches several **sources**: its own [[Plugins]], plus every app that plugs into GNOME search (apps, Settings, Calendar, Contacts, Weather and so on). Each one can be turned on or off.

```bash
qryg source
```

```
  bookmarks   on           Bookmarks
  calc        on           Calculator
  clipboard   on           Clipboard
  colors      on           Colors
  currency    on           Currency
  emoji       on           Emoji
  files       on           Files
  generators  on           Generators
  processes   on           Processes
  session     on           Session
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
qryg source off contacts calendar
qryg source on contacts
qryg source off all
qryg source on all
```

`qryg provider` is an alias. For QryG plugins, `qryg plugin enable|disable NAME` does the same thing.

- A source that's off is never queried, which also makes typing faster.
- **"off (GNOME)"** means the source is disabled in GNOME Settings → Search. `qryg source on` turns it on in both places.
- GNOME Calculator's source is off by default because the [[Calculator]] plugin replaces it.
- Stored in the `disabled-providers` setting, as desktop IDs, or `qryg-search-ID` for plugins.

## Order

Results appear in this order:
1. Colours, calculator, units, currency, generators, time and session actions
2. Apps
3. Bookmarks
4. Windows
5. GNOME's search sources
6. Files
7. Clipboard
8. Emoji
9. Shell
10. Processes
11. Web

Plugins choose their place with `position` and `priority` in their manifest (see [[Writing Plugins]]). The first result overall is the **Top Hit**, and a strong match from any plugin can become it.
