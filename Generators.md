# Generators

UUIDs, md5 and sha hashes, Base64, URL encoding, passwords and random numbers.

| | |
|---|---|
| Prefix | `gen` (with a space) |
| Without the prefix | Yes |
| Plugin id | `generators` |

`Enter` copies the result. The preview shows it in full.

## Examples

| Type | What it does |
|---|---|
| `gen uuid` | A random UUID, also without the prefix |
| `gen password 32` | A random password of 32 characters |
| `gen sha256 hello` | md5, sha1, sha256, sha384 or sha512 of a text |
| `gen base64 hello` | Base64 encode, or `base64d` to decode |
| `gen url a b&c` | URL encode, or `urldecode` |
| `gen random 1 6` | A random number between two numbers |

Type `gen ` alone to see these in the search bar.

## Everything it understands

| Type | Result |
|---|---|
| `uuid`, `guid` | A random UUID v4, lowercase and uppercase |
| `md5 text`, `sha1 …`, `sha256 …`, `sha384 …`, `sha512 …` | The hash of the text |
| `base64 hello`, `b64 hello` | `aGVsbG8=` |
| `base64d aGVsbG8=`, `b64d …`, `unbase64 …` | `hello` |
| `url a b&c`, `urlencode …` | `a%20b%26c` |
| `urldecode a%20b`, `unurl …` | `a b` |
| `password`, `password 32` (or `pass`, `pwgen`) | A random password, 20 characters by default, 4 to 128 |
| `random`, `random 50`, `random 10 20` (or `rand`) | A random whole number: 1 to 100, 1 to 50, or 10 to 20 |

## Passwords

Passwords are made from the system's secure random source (`/dev/urandom`). They use upper and lower case letters, digits and `! @ # $ % ^ & * - _ = +`, without look-alike characters such as `0`, `O`, `1` and `l`.

Generated values stay on your computer. Nothing is sent anywhere.

## Settings

None.

Turn it off: `qryg plugin disable generators`
