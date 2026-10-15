# Windows

Switch to any open window by title or app name.

| | |
|---|---|
| Prefix | `win` (with a space) |
| Without the prefix | Yes, after two characters |
| Plugin id | `windows` |

- In normal searches (two or more characters), matching windows appear just below apps, so typing an app's name still puts the app itself first.
- With `win` and a space, only windows are shown. `win` and a space alone lists every window.

`win` is a word prefix, so it needs the space. Change it with `qryg keyword windows …`, or remove it with `qryg keyword windows none` (see [[Prefixes]]).

## Examples

| Type | What it does |
|---|---|
| `win firefox` | Switch to a window by app name |
| `win readme` | Or by window title |

## Results

Each row shows the window title, the app and the workspace. `Enter` switches to that window, moving to its workspace if needed.

## Settings

None.

Turn it off: `qryg plugin disable windows`
