# Bookmarks

QryG Search keeps its own list of bookmarks, separate from your browser and file manager. A bookmark can point to:

| Type | Example target | `Enter` does |
|---|---|---|
| **File** | `~/Documents/cv.pdf` | Opens it |
| **Folder** | `~/Projects` | Opens it in Files |
| **Location** | `sftp://nas.local/home`, `smb://server/share` | Opens it in Files |
| **Site** | `https://github.com/ru-dr`, `github.com` | Opens it in the browser |
| **Command** | `> df -h` | Runs it in your terminal |

The type is detected automatically.

| | |
|---|---|
| Prefix | `*` (no space needed), and `*+` to add one |
| Without the prefix | Yes, matching bookmarks show up in normal searches by name, target or tag |
| Plugin id | `bookmarks` |

Use `*` to see only bookmarks, or `*` alone to list them all. The prefix can be changed with `qryg keyword bookmarks …` (see [[Prefixes]]); adding then uses the new prefix followed by `+`.

## Examples

| Type | What it does |
|---|---|
| `*docs` | Find a bookmark by name |
| `*+ ~/Projects` | Bookmark a folder, file, site or command |
| `*` | List every bookmark |

Typing `*` alone shows these examples first, then every bookmark.

## Adding

### From a search result

Select a **file, folder, URL or shell command** and press **`Ctrl + D`**, or click **☆** on the row. The star fills in and QryG stays open.

### By typing

Start with `*+`, then an optional name, then the target:

```
*+ ~/Projects
*+ docs ~/Documents
*+ gh https://github.com/ru-dr
*+ nas sftp://nas.local/home
*+ disk usage > df -h
```

A row previews the bookmark ("Add "docs" · folder bookmark · ~/Documents"). `Enter` saves it. Without a name, it uses the file name, site or command. If a bookmark with that target already exists, the row says it will be replaced.

When `*` and some text matches no bookmark, the row offers to add that text as one.

### In the preferences window

`qryg prefs` → **Bookmarks**. Type a name and target, or pick a file or folder with the buttons, then click **Add**.

### From the CLI

```bash
qryg bookmark add docs ~/Documents
qryg bookmark add gh https://github.com/ru-dr --tag work
qryg bookmark add "disk usage" '> df -h'
qryg bookmark list
```

`qryg bm` is a short alias. `--type file|folder|site|location|command` sets the type instead of detecting it.

## Removing

- Select a bookmark in QryG and press **`Ctrl + D`** or click the trash button.
- In a result that's already bookmarked, click ★.
- In preferences, click the trash button.
- From the CLI: `qryg bookmark rm docs`

## Settings

None. The bookmarks themselves are the data.

## Storage

Bookmarks live in `~/.config/qryg-search/bookmarks.json` (`qryg bookmark path` prints the path). It's plain JSON, easy to back up or sync:

```json
[
  {"name": "docs", "target": "~/Documents", "type": "folder"},
  {"name": "disk usage", "target": "> df -h", "type": "command", "tags": ["admin"]}
]
```

Changes made anywhere show up in QryG immediately.
