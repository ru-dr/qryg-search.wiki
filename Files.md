# Files

File results appear in normal searches (after two characters), or only file results with `f` and a space:

```
f report
f cs6650 syllabus
```

`f` is a word prefix, so `firefox` is not a file search. Change it with `yags keyword files /` (see [[Prefixes]]).

## How it searches

1. **plocate index:** a fast, prebuilt index of the whole disk, filtered to your home folder. Queries take about 10 to 100 ms.
2. **Recently used files**, from GNOME's recent files list.
3. **Fresh files:** a live listing of your home folder and your Desktop, Documents, Downloads, Pictures, Music and Videos folders, refreshed every 30 seconds. This covers files created since the index last updated.

All words must appear in the file name.

Results are ranked by:
- **name match:** exact, then starts with, then word start, then contains
- **recency:** recently used files first
- **depth:** shallow paths first
- **favoured folders:** home, Desktop, Documents, Downloads, Pictures, Music, Videos

Hidden files and folders, `node_modules`, `__pycache__`, `site-packages`, `dist-packages`, `vendor`, `target`, `venv` and the Trash are skipped.

## Excluding paths

Package caches and SDKs are excluded by default: `/go/pkg/mod/`, `/sdk/`, `/.cargo/`, `/.rustup/`.

```bash
yags plugin config files exclude-paths '/go/pkg/mod/, /sdk/, /node_modules/, /Android/'
yags reset exclude-paths
```

`yags set exclude-paths …` does the same. It is also under Files in Preferences → Plugins.

## Actions

| Key or button | Action |
|---|---|
| `Enter` | Open with the default app |
| `Ctrl + Shift + E`, `Super + Enter`, or the folder button | Show in Files |
| `Ctrl + Shift + C`, `Super + C`, or the copy button | Copy the full path |
| `Ctrl + D`, or ☆ | Bookmark it |

The preview pane shows the file type, size, modification date, location, and a thumbnail when one exists.

## Index freshness

plocate reindexes once a day. To refresh now:

```bash
sudo updatedb
```

`yags doctor` shows how old the index is.

## Turning it off

```bash
yags plugin disable files
```
