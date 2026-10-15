# Clipboard

Search your clipboard history. This needs the **Copyous** clipboard manager extension.

| | |
|---|---|
| Prefix | `clip` (with a space) |
| Without the prefix | No, clipboard entries **never appear in normal searches** |
| Plugin id | `clipboard` |

- `clip` then text searches clipboard entries: `clip password`. `clip` and a space alone lists the recent history, newest first.
- `Super + 4` or the clipboard button in the bar switches to the Clipboard filter.

Because entries only show with the prefix or the filter, copied passwords don't show up while you're looking for an app.

## Examples

| Type | What it does |
|---|---|
| `clip` | Recent clipboard history |
| `clip password` | Search the history |

## Results

Rows show the entry type (text, code, link, image, file, colour) and when it was copied, such as "5 minutes ago". The preview pane shows the full content. `Enter` copies the entry back to the clipboard.

If Copyous isn't enabled, the clipboard button is hidden. `qryg doctor` reports whether it's found.

## Settings

None.

## Privacy

QryG reads the history Copyous already keeps, inside GNOME Shell. It doesn't store its own copy, and nothing is sent anywhere.

The prefix can be changed: `qryg keyword clipboard cb`. See [[Prefixes]].

Turn it off: `qryg plugin disable clipboard`
