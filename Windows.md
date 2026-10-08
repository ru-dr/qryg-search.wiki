# Windows

Switch to any open window by title or app name.

- In normal searches (two or more characters), matching windows appear after apps.
- With `win` and a space, only windows are shown. `win` and a space alone lists every window.

```
win firefox
win readme
```

`win` is a word prefix, so it needs the space. Change it with `yags keyword windows …`, or remove it with `yags keyword windows none` (see [[Prefixes]]).

Each row shows the window title, the app and the workspace. `Enter` switches to that window, moving to its workspace if needed.

Turn it off: `yags plugin disable windows`
