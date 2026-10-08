# Privacy and Security

## What goes over the network

| Feature | Request | Turn it off |
|---|---|---|
| Currency conversion | `https://open.er-api.com/v6/latest/USD`, at most every 12 hours, only when you type a currency conversion | `yags plugin disable currency` |
| Web search row, site shortcuts, URLs | Only when you press `Enter` on them, and they open in your browser | `yags plugin config web fallback off` (the row only) |

Nothing else in the bundled plugins leaves your machine. File search, bookmarks, the calculator and everything else run locally.

## Plugins you install

Plugins run with your user permissions, and a JavaScript plugin runs inside GNOME Shell. Only install plugins you trust, and read the code first. `yags plugin install` warns about this. See [[Plugins]].

## Clipboard

Clipboard history only appears with the `clip` prefix or the Clipboard filter, **never in normal results**.

## Shell live preview

Commands after `>` can show their output as you type. To keep that safe:

- Only an allowlist of read-only commands runs live (`pwd`, `ls`, `date`, `git status`, …).
- Previews run **without a shell**, so there are no globs, pipes, redirects, command substitution or shell tricks.
- Anything with shell syntax (`; | & < > $ ( ) { } [ ] * ? = ! # % ^`, a backtick) or `sudo`, and arguments like `--output`, `-o`, `--exec`, `-c`, never runs live.
- Each preview is limited to 2 seconds and 6000 characters of output.
- Everything else runs only when you press `Enter`.

Add commands to the allowlist only if they can't change anything, whatever their arguments. `yags plugin config shell live-preview off` disables live output entirely.

## Files yags writes

- `~/.config/yags/bookmarks.json`, your bookmarks
- `~/.cache/yags/custom.css`, generated from your look settings (a fixed size, rewritten on change)
- `~/.cache/yags/plugins/currency/rates.json`, currency rates (a fixed size)
- `~/.cache/yags/plugins/<id>/` and `~/.config/yags/plugins/<id>/`, for any plugin that uses them

yags writes no logs of its own.
