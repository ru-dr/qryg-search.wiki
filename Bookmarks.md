# Bookmarks

yags keeps its own list of bookmarks, separate from your browser and file manager. A bookmark can point to:

| Type | Example target | `Enter` does |
|---|---|---|
| **File** | `~/Documents/cv.pdf` | Opens it |
| **Folder** | `~/Projects` | Opens it in Files |
| **Location** | `sftp://nas.local/home`, `smb://server/share` | Opens it in Files |
| **Site** | `https://github.com/ru-dr`, `github.com` | Opens it in the browser |
| **Command** | `> df -h` | Runs it in your terminal |

The type is detected automatically.

Bookmarks show up in normal searches by name, target or tag. Use `*` to see only bookmarks, or `*` alone to list them all. The prefix can be changed with `yags keyword bookmarks …` (see [[Prefixes]]); adding then uses the new prefix followed by `+`.

## Adding

### From a search result

Select a **file, folder, URL or shell command** and press **`Ctrl + D`**, or click **☆** on the row. The star fills in and yags stays open.

### By typing

Start with `*+`, then an optional name, then the target:

```
*+ ~/Projects
*+ docs ~/Documents
*+ gh https://github.com/ru-dr
*+ nas sftp://nas.local/home
*+ disk usage > df -h
```

A row previews the bookmark ("Add "docs" · folder bookmark · ~/Documents"). `Enter` saves it. Without a name, it uses the file name, site or command.

### In the preferences window

`yags prefs` → **Bookmarks**. Type a name and target, or pick a file or folder with the buttons, then click **Add**.

### From the CLI

```bash
yags bookmark add docs ~/Documents
yags bookmark add gh https://github.com/ru-dr --tag work
yags bookmark add "disk usage" '> df -h'
yags bookmark list
```

## Removing

- Select a bookmark in yags and press **`Ctrl + D`** or click the trash button.
- In a result that's already bookmarked, click ★.
- In preferences, click the trash button.
- From the CLI: `yags bookmark rm docs`

## Storage

Bookmarks live in `~/.config/yags/bookmarks.json` (`yags bookmark path` prints the path). It's plain JSON, easy to back up or sync:

```json
[
  {"name": "docs", "target": "~/Documents", "type": "folder"},
  {"name": "disk usage", "target": "> df -h", "type": "command", "tags": ["admin"]}
]
```

Changes made anywhere show up in yags immediately.
