# Currency

Convert currencies with daily exchange rates from open.er-api.com, cached locally.

| | |
|---|---|
| Prefix | `fx` (with a space) |
| Without the prefix | Yes |
| Plugin id | `currency` |

## Examples

| Type | What it does |
|---|---|
| `fx 50 usd to inr` | Convert, also without the prefix |
| `fx 100 eur` | Convert to your target currencies |
| `fx 2*15 gbp in jpy` | Amounts can be math |

Type `fx ` alone to see these in the search bar.

## What you can type

| Type | Result |
|---|---|
| `50 usd to inr` | The amount in INR, with the rate and its date |
| `100 eur` | Converted into every currency in your target list |
| `$50 to eur`, `€20` | The symbols `$ € £ ¥ ₹` work before the amount |
| `20$ to €` | And after it, or as the target |
| `2*15 gbp in jpy` | The amount can be math |

- Any three-letter ISO currency code works, in any case, as long as the rates include it.
- `to`, `in`, `as`, `into`, `=` and `->` all work between the currencies.
- Results use each currency's own decimals, so yen has none.
- `Enter` copies the converted amount. The preview shows the amount, the rate and the date of the rates.

## Settings

| Setting | Key | What it does |
|---|---|---|
| Target currencies | `currencies` | Used for an amount typed without "to", like "100 eur" |

The default list is `USD, EUR, INR, GBP`.

```bash
qryg plugin config currency currencies 'USD, EUR, INR'   # or: qryg set currencies …
```

## Network and privacy

- Rates come from open.er-api.com, as one daily list of rates against USD. Your amounts and queries are never sent; only the rate list is downloaded.
- The list is fetched the first time you type something that looks like a currency conversion, then cached in `~/.cache/qryg-search/plugins/currency/` and refreshed at most every 12 hours. A failed download is tried again after 10 minutes.
- Turn it off, and no network requests are made at all: `qryg plugin disable currency`
