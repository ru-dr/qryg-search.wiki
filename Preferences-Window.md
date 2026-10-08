# Preferences Window

Open it with `yags prefs`, or from the Extensions app.

| Page | Contents |
|---|---|
| **Keyboard** | Record a new toggle shortcut (it must include Super, Ctrl or Alt; `Esc` cancels), and reset to Super + Space |
| **Appearance** | Style (built-in or one of your CSS styles, with a button to open the styles folder), theme, accent colour, placeholder, width, top offset, rows per section, corner radius, opacity, font size |
| **Features** | A switch for every interface feature |
| **Plugins** | Every plugin, with its settings. See below |
| **Bookmarks** | Add bookmarks (name and target, with file and folder pickers), see them all, delete them |
| **About** | Version, credits, licence |

## Plugins page

- **Your plugins folder:** `~/.local/share/yags/plugins`, with **Open** and **Reload** buttons. Reload picks up new or edited plugins without logging out.
- **Bundled** and **Installed:** one row per plugin. The switch turns it on or off. Expand it to see its type, version and folder, change its **prefix** (empty for none), and edit its own settings.
- **Not loaded:** plugins with an invalid manifest, and the reason. Fix the manifest, then press Reload.

Everything here writes the same settings as the [[CLI|CLI Reference]] and applies live.
