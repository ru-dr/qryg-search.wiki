# Emoji

Search every emoji by name or keyword and copy it.

| | |
|---|---|
| Prefix | `:` (no space needed, `:fire` works) |
| Without the prefix | No, emoji only show up after `:` |
| Plugin id | `emoji` |

## Examples

| Type | What it does |
|---|---|
| `:fire` | Find an emoji by name or keyword |
| `:thumbs up` | Several words |
| `:` | Popular emoji |

Typing `:` alone shows these examples first, then a row of popular emoji.

## Searching

- Names and keywords come from the Unicode CLDR data, so `:happy`, `:party` or `:heart` find what you'd expect.
- With several words, every word must match the name or a keyword. Whole words rank above word starts, and names above keywords.
- Paste an emoji after `:` to find its name.
- Up to 30 results are shown.

## Results

Each row shows the emoji, its name and its first keywords. The preview shows it large, with every keyword and its code points.

| Key or button | Action |
|---|---|
| `Enter` | Copy the emoji |
| Copy name | Copy its name, such as `fire` |
| Copy code point | Copy its code points, such as `U+1F525` |

## Settings

| Setting | Key | What it does |
|---|---|---|
| Skin tone | `skin-tone` | Applied to emoji that support it: `none`, `light`, `medium-light`, `medium`, `medium-dark` or `dark` |

```bash
qryg plugin config emoji skin-tone medium
```

It is also under Emoji in Preferences → Plugins.

## Notes

The emoji list ships with the plugin, so searching works offline and nothing is sent anywhere.

The [`examples/plugins/emoji`](https://github.com/ru-dr/qryg-search/tree/main/examples/plugins/emoji) Python plugin has the same id, so installing it replaces this one. See [[Writing Plugins]].

Turn it off: `qryg plugin disable emoji`
