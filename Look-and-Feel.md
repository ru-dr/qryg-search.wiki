# Look and Feel

## Layout

- **Search bar:** a floating pill with a magnifier on the left, filter buttons on the right, and a clear button.
- **Results card:** a rounded card 10 px below the bar, with sections (Top Hit, Applications, Settings, Files, …) listed down the left and a **preview pane** on the right.
- It opens 22% from the top of the screen, grows downward, and never moves while you type.

## Top Hit

The best overall match is lifted into its own **Top Hit** section, with a bigger icon. `Enter` opens it. `yags feature off top-hit` turns it off.

## Inline completion

Typing `fir` shows faded `efox — Application` right after your cursor. **`Tab`** or **`→`** accepts it. When the top hit doesn't start with what you typed, you see its name and kind instead (` — Privacy & Security (Settings)`). `yags feature off completion` turns it off.

## Bar icon

The magnifier turns into the selected result's icon, such as the Firefox logo or a file type icon. `yags feature off bar-icon` turns it off.

## Preview pane

Details for the selected result:

| Result | Preview |
|---|---|
| App | Icon, description, install location |
| File | Thumbnail or icon, type, size, modified date, folder |
| Colour | Spectrum, every format, contrast, luminance (see [[Colors]]) |
| Shell | Live output, exit code |
| Clipboard | Full content, type, when copied |
| Bookmark | Type, target |
| Calculator | The result |

`yags feature off preview` turns it off.

## Filter buttons

Apps, Files, Actions and Clipboard buttons in the bar, also on `Super + 1` to `Super + 4`. The placeholder changes to "Search Apps" and so on. `Backspace` on an empty bar clears the filter. `yags feature off filters` hides them.

## Row action buttons

Small buttons on the selected row:

| Button | Shows on | Key |
|---|---|---|
| New window | Apps that support it | `Ctrl + Enter` |
| Open containing folder | Files, folder and file bookmarks | `Ctrl + Shift + E` |
| Copy | Anything with a path or value | `Ctrl + Shift + C` |
| ☆ / ★ Bookmark | Files, folders, URLs, shell commands | `Ctrl + D` |
| Remove bookmark | Bookmarks | `Ctrl + D` |

`yags feature off row-actions` hides them.

## Remember last search

Reopening shows your previous query, fully selected, so typing replaces it and `→` keeps it. `yags feature off remember-query` turns it off.

## Bounce

A slight spring when it opens. `yags feature off bounce` gives a plain fade instead.

## Themes

```bash
yags theme default    # follow the system light/dark setting (live)
yags theme dark
yags theme light
```

## Custom styles

A style is a CSS file in `~/.config/yags/styles/`. It applies on top of the built-in look and overrides it, and every save applies straight away.

```bash
yags style new mine   # start from an example
yags style use mine
yags style off        # back to the built-in look
```

```css
.yags-bar, .yags-results { border-radius: 0; border: 2px solid #ff375f; }
.theme-light .yags-results { background-color: #ffffff; }
```

Selectors are scoped to yags automatically, and `.theme-light` targets light mode. The full selector list is in the [style guide](https://github.com/ru-dr/yags/blob/main/docs/STYLES.md).

## Customising the look

```bash
yags accent '#ff375f'        # selected row, active filter, caret
yags set corner-radius 14    # card radius; the bar, rows and preview follow it
yags set opacity 90          # bar and card opacity, 50–100
yags set font-size 22        # search bar text
yags set width 760
yags set top-offset 25       # % from the top of the screen
yags set max-rows 7          # results per section
yags set placeholder 'Search anything'
```

Changes apply instantly. See [[Configuration]].
