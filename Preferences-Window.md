# Preferences Window

Open it with `qryg prefs`, or from the Extensions app. The search button at the top finds any setting.

| Page | Contents |
|---|---|
| **Keyboard** | Record a new toggle shortcut (it must include Super, Ctrl or Alt; `Esc` cancels), and reset to Super + Space |
| **Appearance** | Style (built-in or one of your CSS styles, with a button to open the styles folder), theme, accent colour (with a colour picker), placeholder, width, top offset, rows per section, corner radius, opacity, font size, and a **Reset appearance** button for the accent colour, corner radius, opacity and font size |
| **Features** | A switch for every interface feature, and **Result priority**: which kinds of result come first and give the Top Hit |
| **Plugins** | Every plugin, with its prefix, usage examples and settings, and a box to install new ones. See below |
| **Bookmarks** | Add bookmarks (an optional name and a target, with file and folder pickers), see them all, delete them |
| **About** | Version, source, credits, licence |

## Plugins page

- **Your plugins folder:** `~/.local/share/qryg-search/plugins`, with **Open** and **Reload** buttons. Reload picks up new or edited plugins without logging out.
- **Install a plugin:** paste a folder, git repository, archive or `manifest.json` URL and press **Install**. It shows what the plugin is and where it comes from, with a warning to review its code, before anything is installed. These are the same sources as `qryg plugin install`.
- **Bundled** and **Installed:** one row per plugin, with its description and prefix. The switch turns it on or off. Expand it to see its type, version and folder, change its **prefix** (empty for none), read its examples under **How to use**, and edit its own settings. A plugin that failed or timed out while running shows a warning with its last error.
- **Not loaded:** plugins with an invalid manifest, for example one without a prefix or usage examples, and the reason. Fix the manifest, then press Reload.

Everything here writes the same settings as the [[CLI|CLI Reference]] and applies live.
