# Web Search

## Search the web from any query

Every search ends with a **"Search google.com"** row. Select it, or press `Enter` when nothing else matched, to search the web for what you typed.

```bash
yags set search-engine 'https://duckduckgo.com/?q=%s'
yags feature off web-fallback     # hide the row
```

## Web only: `??`

```
?? gnome shell extensions
```

## Open URLs

Type a URL or domain and yags offers to open it:

```
github.com
https://example.org/path
localhost:3000
```

Plain file names like `notes.md` are not treated as sites.

## Site shortcuts

The first word picks a site:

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

Add your own. Each entry is `key|Name|url`, where `%s` is replaced by the query:

```bash
yags set web-shortcuts 'g|Google|https://www.google.com/search?q=%s, yt|YouTube|https://www.youtube.com/results?search_query=%s, fh|Flathub|https://flathub.org/apps/search?q=%s'
```

## Bookmark a site

Select an "Open in browser" row and press `Ctrl + D`. See [[Bookmarks]].
