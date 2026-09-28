# Search Sources

yags searches several **sources**: its own plugins, plus every app that plugs into GNOME search. Each one can be turned on or off.

```bash
yags provider
```

```
  calc        on     Calculator, units, currency, dev tools  (=)
  apps        on     Applications and system actions
  bookmarks   on     yags bookmarks  (*)
  windows     on     Open windows  (<)
  files       on     File search  (?)
  clipboard   on     Clipboard history  (:)
  shell       on     Shell commands  (>)
  web         on     Web search and URLs  (??)
  calculator  off    org.gnome.Calculator
  calendar    on     org.gnome.Calendar
  contacts    on     org.gnome.Contacts
  settings    on     org.gnome.Settings
  weather     on     org.gnome.Weather
  nautilus    off (GNOME)  org.gnome.Nautilus
  …
```

```bash
yags provider off contacts calendar
yags provider on contacts
yags provider off all
yags provider on all
```

- A source that's off is never queried, which also makes typing faster.
- **"off (GNOME)"** means the source is disabled in GNOME Settings → Search. `yags provider on` turns it on in both places.
- GNOME Calculator's source is off by default because the [[Calculator]] plugin replaces it.
- Stored in the `disabled-providers` setting, as desktop IDs or plugin IDs.

## Order

Results appear in this order:
1. Calculator
2. Apps
3. Bookmarks
4. Windows
5. GNOME's search sources
6. Files
7. Clipboard
8. Shell
9. Web

The first result overall is the **Top Hit**.
