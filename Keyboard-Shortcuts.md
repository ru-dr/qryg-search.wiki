# Keyboard Shortcuts

## Opening

| Key | Action |
|---|---|
| `Super + Space` | Open or close (change it with `qryg shortcut`) |
| `Super` | Close |
| `Esc` | Clear the filter, then the text, then close |

`Super + Space` used to switch keyboard layouts in GNOME. If you use several layouts, move that to another key, or pick a different QryG shortcut. `qryg doctor` lists conflicts. The key press never reaches the app behind QryG, even a fullscreen one.

## In the search bar

| Key | Action |
|---|---|
| `↑` `↓` | Move through results |
| `Tab` / `→` | Accept the inline completion, with the cursor at the end of the text (otherwise move into the results) |
| `Enter` | Open or run the selected result |
| `Backspace` on an empty bar | Clear the active filter |

When a plugin shows its usage examples, for example after you type a prefix on its own, `Tab` completes the selected example and `Enter` fills it in. See [[Prefixes]].

## On the selected result

| Key | Action |
|---|---|
| `Ctrl + Enter` | New window of the selected app |
| `Ctrl + Shift + E` or `Super + Enter` | Show the file in its folder |
| `Ctrl + Shift + C` or `Super + C` | Copy the path or value |
| `Ctrl + D` | Bookmark it, or remove the bookmark |

`Super + Enter` and `Super + C` can be turned off with `qryg feature off file-actions`. The `Ctrl` versions always work.

## Filters

| Key | Filter |
|---|---|
| `Super + 1` | Apps (and windows) |
| `Super + 2` | Files |
| `Super + 3` | Actions (system actions, Settings, calculator) |
| `Super + 4` | Clipboard |
| `Ctrl + Tab` / `Ctrl + Shift + Tab` | Next or previous filter |

Press the same `Super` key again to clear the filter, or `Esc` or `Backspace` on an empty bar. The Clipboard filter only shows when the Copyous extension is enabled. While QryG is open, GNOME's own `Super + 1` to `4` app shortcuts (and dock app shortcuts) are paused, and they come back when it closes.
