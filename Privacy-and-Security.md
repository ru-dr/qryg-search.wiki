# Privacy and Security

QryG Search has no telemetry or analytics, and sends nothing about you or your searches anywhere.

## What goes over the network

| Feature | Request | Turn it off |
|---|---|---|
| Currency conversion | `https://open.er-api.com/v6/latest/USD`, for the daily exchange rates. Only when you type a currency conversion, and at most every 12 hours, because the reply is cached on disk. What you typed is not sent | `qryg plugin disable currency` |
| Web search row, site shortcuts, URLs | Nothing until you press `Enter` on one. It then opens in your browser, which sends the search to your search engine or site | `qryg plugin config web fallback off` (the row only) |
| Installing a plugin from a link | `qryg plugin install` or Preferences → Plugins → *Install a plugin* downloads from the git repository, archive or `manifest.json` URL you give it. `qryg plugin update` fetches the recorded source again | Only when you run it |
| Updating QryG | `qryg update` fetches from the git remote of your QryG checkout | Only when you run it |
| Plugins you install | A plugin can make its own requests, for example with `api.fetchJson` | Disable or remove the plugin |

Nothing else in the bundled plugins leaves your machine. File search, bookmarks, the calculator, units, colours, time and everything else run locally.

## Clipboard

- QryG writes to the clipboard only when you ask: pressing `Enter` on an answer such as a calculator result, a copy button, or `Ctrl + Shift + C`.
- The [[Clipboard]] plugin reads your history from the Copyous extension, if it is installed. It reads it locally and never sends it anywhere.
- Clipboard history only appears with the `clip` prefix or the Clipboard filter, **never in normal results**.

## Plugins run code

Plugins run code on your computer:

- A **JavaScript plugin** runs inside GNOME Shell, with full access to your session.
- A **script plugin** runs as your user, with your permissions.

Only install plugins from sources you trust, and read the code first. To help with that, `qryg plugin install`:

- checks the manifest, then shows what it is about to install (name, id, version, author, what the plugin type can do, the source, the target folder and any plugin it replaces) with a warning, and asks `Install? [y/N]` before writing anything. `--yes` skips the question.
- **refuses a plugin with a link that leads outside its folder**, whatever the source.
- checks archives for absolute paths and `..`, and limits them to 50 MB.

Preferences → Plugins → *Install a plugin* shows the same summary. A plugin from your plugins folder replaces a bundled one with the same id, and installed plugins can't use the `toggle` or `gsetting` manifest fields that tie bundled plugins to QryG's own settings. See [[Plugins]] and [[Writing Plugins]].

## Shell live preview

Commands after `>` can show their output as you type. To keep that safe:

- Only an allowlist of read-only commands runs live (`pwd`, `ls`, `date`, `git status`, …), matched on their first words.
- Previews run **without a shell**, so there are no globs, pipes, redirects, command substitution or shell tricks.
- Anything with shell syntax (`; | & < > $ ( ) { } [ ] * ? = ! # % ^ \`, a backtick) or `sudo`, and arguments like `--output`, `-o`, `--exec`, `-c`, `--config`, never runs live.
- Each preview is limited to 2 seconds and 6000 characters of output.
- Everything else runs only when you press `Enter`, in your terminal.

Add commands to the allowlist only if they can't change anything, whatever their arguments. `qryg plugin config shell live-preview off` disables live output entirely. See [[Shell]].

## Passwords and random values

Generated passwords (`gen password 32`) use the system's secure random source, `/dev/urandom`, without bias towards any characters.

## Files QryG writes

- `~/.config/qryg-search/bookmarks.json`, your bookmarks
- `~/.config/qryg-search/styles/`, your custom styles
- `~/.cache/qryg-search/custom.css`, generated from your look settings (a fixed size, rewritten on change)
- `~/.cache/qryg-search/plugins/currency/`, the cached currency rates (a fixed size)
- `~/.local/share/qryg-search/plugins/`, plugins you install or create
- `~/.cache/qryg-search/plugins/<id>/` and `~/.config/qryg-search/plugins/<id>/`, for any plugin that uses them

Settings are stored in GNOME's settings database (dconf). QryG keeps no log files of its own; errors, and plugins' `api.log` output, go to the system journal.
