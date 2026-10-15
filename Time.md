# Time

The current time in several formats, world clocks like `time tokyo` or `utc+2`, and Unix timestamps as dates.

| | |
|---|---|
| Prefix | `tz` (with a space) |
| Without the prefix | Yes, for `now`, `time tokyo`, `utc+2` and timestamps |
| Plugin id | `time` |

## Examples

| Type | What it does |
|---|---|
| `tz` | The time now in several formats, and your world clocks |
| `tz tokyo` | The time in a city or country. `time tokyo` works without the prefix |
| `tz utc+5:30` | The time at a UTC offset |
| `tz 1700000000` | A Unix timestamp as a date |

Type `tz ` alone to see these in the search bar, followed by the time now.

## The time now

`now`, `time`, `date`, `unix`, `epoch` or `timestamp` (or `tz` alone) shows:

| Row | Example |
|---|---|
| Local time | `Thu 15 Oct 2026, 14:40:16 EDT` |
| ISO 8601 UTC | `2026-10-15T18:40:16Z` |
| Unix seconds | `1792089616` |
| Unix milliseconds | `1792089616071` |

followed by your world clocks, if you have set any.

## World clocks

| Type | Result |
|---|---|
| `time tokyo`, `time in new york`, `tokyo time` | The time in a city |
| `time japan` | The time in a country |
| `now utc`, `time pst`, `time ist` | Common zone abbreviations work too |
| `utc+2`, `utc+5:30`, `gmt-8` | The time at a UTC offset |
| `tz tokyo`, `tz in tokyo` | With the prefix, the word `time` isn't needed |

Without the prefix, a place needs `time`, `now`, `date` or `clock` before or after it. A UTC or GMT offset works on its own.

Each row shows the time, the date, the UTC offset and how far ahead or behind your own time it is. `Enter` copies the row, and the **Copy ISO 8601** button copies the full date and time with its offset. Up to six matching places are shown.

## Unix timestamps

A 10-digit number (seconds) or 13-digit number (milliseconds) is shown as a date, in local time, ISO 8601 UTC and Unix seconds, plus how long ago it was:

```
1700000000       → Tue 14 Nov 2023 …, 2 years ago
1700000000000
ts 1700000000
```

## Settings

| Setting | Key | What it does |
|---|---|---|
| World clocks | `clocks` | Places or zones shown with "time", like Tokyo, Europe/Berlin or UTC+5:30 |

```bash
qryg plugin config time clocks 'Tokyo, Europe/Berlin, UTC+5:30'
```

It is also under Time in Preferences → Plugins.

## Notes

Place names come from the system time zone database in `/usr/share/zoneinfo`. Nothing is fetched from the network.

Turn it off: `qryg plugin disable time`
