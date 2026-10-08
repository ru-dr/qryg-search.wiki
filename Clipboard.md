# Clipboard

Search your clipboard history. This needs the **Copyous** clipboard manager extension.

- `clip` then text searches clipboard entries: `clip api key`. `clip` and a space alone lists the history.
- `Super + 4` or the clipboard button in the bar switches to the Clipboard filter

Clipboard entries **never appear in normal searches**, so copied passwords don't show up while you're looking for an app.

Rows show the entry type (text, code, link, image, file, colour) and when it was copied. The preview pane shows the full content. `Enter` copies the entry back to the clipboard.

If Copyous isn't enabled, the clipboard button is hidden. `yags doctor` reports whether it's found.

The prefix can be changed: `yags keyword clipboard cb`. See [[Prefixes]].

Turn it off: `yags plugin disable clipboard`
