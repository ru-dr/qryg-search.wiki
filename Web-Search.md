# Web Search

Search the web, use site shortcuts like `yt lofi`, and open URLs.

| | |
|---|---|
| Prefix | `?` (no space needed) |
| Without the prefix | Yes: URLs, site shortcuts and the web search row all work in normal searches |
| Plugin id | `web` |

## Examples

| Type | What it does |
|---|---|
| `?gnome shell` | Search the web |
| `?yt lofi` | Site shortcuts like `yt`, `gh`, `w` and `maps`, also without the prefix |
| `?github.com` | Open a URL |

Type `?` alone to see these in the search bar.

## Search the web from any query

Every search ends with a **"Search google.com"** row. Select it, or press `Enter` when nothing else matched, to search the web for what you typed. The row names the host of your search engine.

## Web only: `?`

```
? gnome shell extensions
?gnome
```

With `?`, the web search row is shown even when the fallback row is off. Change the prefix with `qryg keyword web …` (see [[Prefixes]]).

## Open URLs

Type a URL or domain and QryG Search offers to open it:

```
github.com
https://example.org/path
localhost:3000
```

Plain file names like `notes.md` are not treated as sites.

## Site shortcuts

The first word picks a site. Shortcuts work in normal searches, with no prefix:

| Shortcut | Site | Example |
|---|---|---|
| `g` | Google | `g gnome 50 release` |
| `ddg` | DuckDuckGo | `ddg privacy` |
| `yt` | YouTube | `yt lofi beats` |
| `gh` | GitHub | `gh gnome shell extension` |
| `w` | Wikipedia | `w wayland` |
| `maps` | Google Maps | `maps coffee near me` |
| `r` | Reddit | `r linux` |
| `so` | Stack Overflow | `so gjs promise` |
| `mdn` | MDN | `mdn flexbox` |
| `npm` | npm | `npm react` |
| `pypi` | PyPI | `pypi requests` |
| `aw` | Arch Wiki | `aw systemd` |

## Settings

| Setting | Key | What it does |
|---|---|---|
| Search the web row | `fallback` | Offer a web search at the end of every search |
| Search engine | `engine` | URL with `%s` for the query |
| Site shortcuts | `shortcuts` | `key\|Name\|url` entries |

```bash
qryg plugin config web engine 'https://duckduckgo.com/?q=%s'   # or: qryg set search-engine …
qryg plugin config web fallback off                             # hide the row
```

Add your own shortcuts. Each entry is `key|Name|url`, where `%s` is replaced by the query:

```bash
qryg plugin config web shortcuts 'g|Google|https://www.google.com/search?q=%s, yt|YouTube|https://www.youtube.com/results?search_query=%s, fh|Flathub|https://flathub.org/apps/search?q=%s'
```

These settings are also under Web in Preferences → Plugins.

## Privacy

Nothing is sent while you type. Your query only goes to the search engine or site when you open a web search row.

## Bookmark a site

Select an "Open in browser" row and press `Ctrl + D`. See [[Bookmarks]].
