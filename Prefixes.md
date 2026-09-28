# Prefixes

Start your query with a prefix to search **only** that plugin. Without a prefix, every source is searched together.

| Prefix | Plugin | Example |
|---|---|---|
| `=` | [[Calculator]] | `= 2pi`, `= sqrt(2)*3` |
| `>` | [[Shell]] | `> pwd`, `> git status` |
| `<` | [[Windows]] | `< firefox` |
| `?` | [[Files]] | `? report` |
| `??` | [[Web Search]] | `?? gnome shell extensions` |
| `*` | [[Bookmarks]] | `* docs` lists matching bookmarks |
| `*+` | [[Bookmarks]], add | `*+ ~/Projects`, `*+ gh https://github.com` |
| `:` | [[Clipboard]] | `: api key` |

Print the list any time:

```bash
yags keywords
```

Turn prefixes off:

```bash
yags feature off keywords
```

## Why use a prefix

- **Faster:** other sources aren't even queried.
- **Unambiguous:** `= 2pi` is always math, even though `2pi` alone doesn't look like an expression.
- **Required for some plugins:** the shell only runs after `>`.
