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

Results are grouped by kind, in the order set by **result priority**. The first group with a match gives the **Top Hit**. The default order:

1. **Apps:** applications, system actions and [[Windows]]
2. **Actions:** [[Calculator]], [[Units]], [[Currency]], [[Colors]], [[Time]], [[Generators]], [[Session]], [[Shell]], [[Processes]], and GNOME Settings
3. **Files:** [[Files]]
4. **Other:** [[Bookmarks]], [[Emoji]], [[Web Search]] and GNOME's other search sources
5. **Clipboard:** [[Clipboard]]

Change it in **Preferences → Features → Result priority**, or with the CLI. Kinds you leave out keep their default place:

```bash
qryg set result-priority 'files, apps'   # files first, so an exact file name becomes the Top Hit
qryg reset result-priority               # back to apps first
```

Within one kind, plugins are ordered by `position` and `priority` in their manifest, and a plugin's scored results can move it up past others of the same kind (see [[Writing Plugins]]). A score never moves a plugin past a kind that comes earlier.
