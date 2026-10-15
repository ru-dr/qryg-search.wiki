# Prefixes

Start your query with a prefix to search **only** that plugin. Without a prefix, every source is searched together.

Every bundled plugin has a prefix. These are the defaults:

| Prefix | Plugin | Example | Without the prefix |
|---|---|---|---|
| `=` | [[Calculator]], only | `= pi`, `=0xff to bin` | Yes, for anything that looks like math |
| `>` | [[Shell]] | `> pwd`, `> git status` | No |
| `?` | [[Web Search]] | `? gnome shell` | Yes: URLs, site shortcuts and the web search row |
| `*` | [[Bookmarks]] | `* docs` lists matching bookmarks | Yes, by name, target or tag |
| `*+` | [[Bookmarks]], add | `*+ ~/Projects`, `*+ gh https://github.com` | No |
| `:` | [[Emoji]] | `:fire`, `:thumbs up` | No |
| `f` | [[Files]] | `f invoice` | Yes, after two characters |
| `win` | [[Windows]] | `win firefox` | Yes, after two characters |
| `clip` | [[Clipboard]] | `clip password` | No |
| `kill` | [[Processes]] | `kill firefox` | No |
| `conv` | [[Units]] | `conv 10 km to mi` | Yes |
| `fx` | [[Currency]] | `fx 50 usd to inr` | Yes |
| `col` | [[Colors]] | `col 0a84ff` | Yes, for `#…`, `rgb()` and `hsl()` |
| `tz` | [[Time]] | `tz tokyo`, `tz utc+5:30` | Yes, like `time tokyo` or `utc+2` |
| `gen` | [[Generators]] | `gen uuid`, `gen password 32` | Yes |
| `session` | [[Session]] | `session` lists every action | Yes, like `lock` or `restart` |

`qryg keyword` prints the prefixes in use, with an example of each:

```
  bookmarks   *        *query
  calc        =        =query
  clipboard   clip     clip query
  ...
```

## Seeing how to use a plugin

Type a prefix on its own, like `=` or `gen ` (with the space), and the plugin's usage examples come first, followed by its results for an empty query, if it has any. A query the plugin has nothing for shows the examples too, with the ones closest to what you typed first.

- `Tab` completes the top example.
- `Enter` fills in the selected one.

The examples are also under **How to use** in **Preferences → Plugins**, and in `qryg plugin info ID`. See [[Plugins]].

## How prefixes match

- A **symbol** prefix, such as `>` or `=`, needs no space: `>ls` works.
- A **word** prefix, one that starts with a letter or digit, such as `f` or `win`, needs a space after it: `f report`. `firefox` is not a file search.
- When prefixes overlap, the longest one wins.

## Changing them

Every prefix can be changed or removed:

```bash
qryg keyword                 # list them
qryg keyword files /         # files now uses "/"
qryg keyword windows none    # no prefix
qryg keyword files default   # back to "f"
```

A prefix is 1 to 12 characters without spaces. You can also change them in **Preferences → Plugins**, under each plugin. `qryg doctor` warns when two plugins use the same prefix.

`qryg keywords` still works as an alias.

Turn prefixes off entirely:

```bash
qryg feature off keywords
```

## Why use a prefix

- **Faster:** other sources aren't even queried.
- **Unambiguous:** `= pi` is always math, even though `pi` alone doesn't look like an expression. `col 0a84ff` is a colour without the `#`.
- **Shows the guide:** the prefix alone lists what the plugin can do.
- **Required for some plugins:** the shell, emoji, processes and clipboard only answer after their prefix (or, for the clipboard, in its filter).
