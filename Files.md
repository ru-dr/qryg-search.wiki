# Files

Fast file search in your home folder, with the plocate index, recently used files and a live view of your home folders.

| | |
|---|---|
| Prefix | `f` (with a space) |
| Without the prefix | Yes, after two characters |
| Plugin id | `files` |

File results appear in normal searches, or only file results with `f` and a space:

```
f invoice
f report pdf
```

`f` is a word prefix, so `firefox` is not a file search. Change it with `qryg keyword files /` (see [[Prefixes]]).

## Examples

| Type | What it does |
|---|---|
| `f invoice` | Search file names with plocate |
| `f report pdf` | Every word must match |

## How it searches

1. **plocate index:** a fast, prebuilt index of the whole disk, filtered to your home folder.
2. **Recently used files**, from GNOME's recent files list.
3. **Fresh files:** a live listing of your home folder and your Desktop, Documents, Downloads, Pictures, Music and Videos folders, refreshed every 30 seconds. This covers files created since the index last updated.

All words must appear in the file name, in any case. Without plocate installed, only recent and fresh files are found.

Results are ranked by:
- **name match:** exact, then starts with, then word start, then contains
- **recency:** recently used files first
- **depth:** shallow paths first
- **favoured folders:** home, Desktop, Documents, Downloads, Pictures, Music, Videos

Hidden files and folders, `node_modules`, `__pycache__`, `site-packages`, `dist-packages`, `vendor`, `target`, `venv` and the Trash are skipped.

## Settings

| Setting | Key | What it does |
|---|---|---|
| Excluded paths | `exclude-paths` | Path fragments that never show up |

Package caches and SDKs are excluded by default: `/go/pkg/mod/`, `/sdk/`, `/.cargo/`, `/.rustup/`.

```bash
qryg plugin config files exclude-paths '/go/pkg/mod/, /sdk/, /node_modules/, /Android/'
qryg reset exclude-paths
```

`qryg set exclude-paths …` does the same. It is also under Files in Preferences → Plugins.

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

`qryg doctor` shows how old the index is.

## Turning it off

```bash
qryg plugin disable files
```
