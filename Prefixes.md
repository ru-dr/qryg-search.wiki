# Prefixes

Start your query with a prefix to search **only** that plugin. Without a prefix, every source is searched together.

These are the defaults:

| Prefix | Plugin | Example |
|---|---|---|
| `=` | [[Calculator]], only | `= pi`, `= sqrt(2)*3` |
| `>` | [[Shell]] | `> pwd`, `> git status` |
| `?` | [[Web Search]] | `? gnome shell extensions` |
| `*` | [[Bookmarks]] | `* docs` lists matching bookmarks |
| `*+` | [[Bookmarks]], add | `*+ ~/Projects`, `*+ gh https://github.com` |
| `f` | [[Files]] | `f report` |
| `win` | [[Windows]] | `win firefox` |
| `clip` | [[Clipboard]] | `clip api key` |

Colours, units, currency, time and generators have no prefix. They answer on their own when the query looks like one of theirs.

## How prefixes match

- A **symbol** prefix, such as `>` or `=`, needs no space: `>ls` works.
- A **word** prefix, one that starts with a letter or digit, such as `f` or `win`, needs a space after it: `f report`. `firefox` is not a file search.
- When prefixes overlap, the longest one wins.

## Changing them

Every prefix can be changed or removed:

```bash
yags keyword                 # list them
yags keyword files /         # files now uses "/"
yags keyword windows none    # no prefix
yags keyword files default   # back to "f"
```

A prefix is 1 to 12 characters without spaces. You can also change them in **Preferences → Plugins**, under each plugin. `yags doctor` warns when two plugins use the same prefix.

`yags keywords` still works as an alias.

Turn prefixes off entirely:

```bash
yags feature off keywords
```

## Why use a prefix

- **Faster:** other sources aren't even queried.
- **Unambiguous:** `= pi` is always math, even though `pi` alone doesn't look like an expression.
- **Required for some plugins:** the shell only runs after `>`, and the clipboard only shows up with `clip` or its filter.
