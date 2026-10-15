# Look and Feel

`qryg feature` lists every interface feature and whether it is on. Each section below names the one that turns it off.

## Layout

- **Search bar:** a floating pill with a magnifier on the left, filter buttons on the right, and a clear button.
- **Results card:** a rounded card 10 px below the bar, with sections (Top Hit, Applications, Settings, Files, …) listed down the left and a **preview pane** on the right.
- It opens 22% from the top of the screen (`top-offset`), grows downward, and never moves while you type.

## Top Hit

The best overall match is lifted into its own **Top Hit** section, with a bigger icon. `Enter` opens it. `qryg feature off top-hit` turns it off.

## Inline completion

Typing `fir` shows faded `efox — Application` right after your cursor. **`Tab`** or **`→`** accepts it. When the top hit doesn't start with what you typed, you see its name and kind instead (` — Privacy & Security (Settings)`). `qryg feature off completion` turns it off.

## Bar icon

The magnifier turns into the selected result's icon, such as the Firefox logo or a file type icon. `qryg feature off bar-icon` turns it off.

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
| A plugin prefix alone | The plugin's usage examples |

`qryg feature off preview` turns it off.

## Filter buttons

Apps, Files, Actions and Clipboard buttons in the bar, also on `Super + 1` to `Super + 4`, and `Ctrl + Tab` / `Ctrl + Shift + Tab` cycle through them. The placeholder changes to "Search Apps" and so on. `Backspace` on an empty bar clears the filter. `qryg feature off filters` hides them.

## Row action buttons

Small buttons on the selected row:

| Button | Shows on | Key |
|---|---|---|
| New window | Apps that support it | `Ctrl + Enter` |
| Open containing folder | Files, folder and file bookmarks | `Ctrl + Shift + E` |
| Copy | Anything with a path or value | `Ctrl + Shift + C` |
| ☆ / ★ Bookmark | Files, folders, URLs, shell commands | `Ctrl + D` |
| Remove bookmark | Bookmarks | `Ctrl + D` |

`qryg feature off row-actions` hides them.

## Remember last search

Reopening shows your previous query, fully selected, so typing replaces it and `→` keeps it. `qryg feature off remember-query` turns it off.

## Bounce

A slight spring when it opens. `qryg feature off bounce` gives a plain fade instead.

## Themes

```bash
qryg theme            # show the current theme
qryg theme default    # follow the system light/dark setting (live)
qryg theme dark
qryg theme light
```

The same choice is **Preferences → Appearance → Theme**.

## Custom styles

A style is a CSS file in `~/.config/qryg-search/styles/`. It applies on top of the built-in look and overrides it, including the accent, radius and opacity settings, and every save applies straight away.

```bash
qryg style                 # list styles and see which one is active
qryg style new mine        # start from an example
qryg style new other ~/Downloads/other.css   # start from someone else's file
qryg style use mine
qryg style path mine       # print the file's path
qryg style dir             # print the styles folder
qryg style off             # back to the built-in look
qryg style rm mine
```

You can also pick a style in **Preferences → Appearance → Style**, which has a button to open the styles folder. Style names use letters, digits, dashes and underscores. The repository has example styles in [`examples/styles`](https://github.com/ru-dr/qryg-search/tree/main/examples/styles) (`graphite`, `square`).

```css
.qryg-search-bar, .qryg-search-results { border-radius: 0; border: 2px solid #ff375f; }
.theme-light .qryg-search-results { background-color: #ffffff; }
```

- Selectors are scoped to QryG automatically, so they never affect the rest of GNOME Shell. You don't need `!important`.
- `.theme-light` targets light mode, and `.qryg-search-container` the outer window.
- GNOME Shell CSS is a subset of web CSS: colours, `border`, `border-radius`, `padding`, `margin`, `spacing`, `font-*`, `box-shadow` and `background-gradient-*` work; variables, `@media`, `display` and grid don't.
- On short screens QryG lowers the window's `max-height` (560px by default) so it fits, and that overrides a `max-height` in your style.

Common selectors:

| Selector | Element |
|---|---|
| `.qryg-search-bar`, `.qryg-search-bar StEntry` | The search bar and its text field |
| `.qryg-search-ghost` | The inline completion text |
| `.qryg-search-filter-button`, `.qryg-search-filter-button:checked` | Filter buttons, and the active one |
| `.qryg-search-results`, `.qryg-search-section`, `.qryg-search-section-header` | The results card, its sections and their titles |
| `.list-search-result`, `.list-search-result:selected` | A result row, and the selected one |
| `.qryg-search-top-hit` | The Top Hit row |
| `.qryg-search-row-action` | The buttons on the selected row |
| `.qryg-search-preview`, `.qryg-search-preview-title`, `.qryg-search-preview-code` | The preview pane and its text |
| `.qryg-search-preview-example` (`.current` on the highlighted one), `.qryg-search-preview-example-query`, `.qryg-search-preview-example-text` | Usage examples in the preview |

The full selector list is in the [style guide](https://github.com/ru-dr/qryg-search/blob/main/docs/STYLES.md). `qryg doctor` tells you when the active style file is missing.

## Customising the look

```bash
qryg accent                  # show the accent colour
qryg accent '#ff375f'        # selected row, active filter, caret (#rrggbb)
qryg set corner-radius 14    # card radius, 0–40; the bar, rows and preview follow it
qryg set opacity 90          # bar and card opacity, 50–100
qryg set font-size 22        # search bar text, 12–32; rows and the preview scale with it
qryg set width 760           # 400–1200 pixels
qryg set top-offset 25       # % from the top of the screen, 5–60
qryg set max-rows 7          # results per section, 1–15
qryg set placeholder 'Search anything'
```

All of these are also in **Preferences → Appearance**, which has a **Reset appearance** button for the accent colour, corner radius, opacity and font size. Changes apply instantly. See [[Configuration]].
