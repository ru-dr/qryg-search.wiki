# Session

Lock, suspend, hibernate, log out, restart and power off from the search bar.

| | |
|---|---|
| Prefix | `session` (with a space) |
| Without the prefix | Yes, after three characters, like `lock` or `restart` |
| Plugin id | `session` |

## Examples

| Type | What it does |
|---|---|
| `session` | Every session action |
| `session lock` | Lock the screen, also without the prefix |
| `session suspend` | Suspend the computer |
| `session hibernate` | Hibernate, when the system allows it |
| `session restart` | Restart, log out or power off, after GNOME asks |

Typing `session ` alone shows these examples first, then every action.

## Actions

| Action | Words that find it | What happens |
|---|---|---|
| Lock | `lock`, `lock screen`, `screen lock` | Locks the screen |
| Suspend | `suspend`, `sleep` | Suspends the computer |
| Hibernate | `hibernate` | Saves the session to disk and powers off |
| Log Out | `log out`, `logout`, `sign out`, `log off` | Asks first, then ends the session |
| Restart | `restart`, `reboot` | Asks first, then restarts |
| Power Off | `power off`, `shutdown`, `shut down`, `turn off` | Asks first, then shuts down |

- The start of a word is enough: `rest` finds Restart. Without the prefix, type at least three characters. With it, shorter words work too, so `session lo` finds Lock and Log Out.
- Log out, restart and power off show GNOME's own confirmation dialog, so a stray `Enter` can't end your session.
- Lock, suspend and hibernate happen straight away.
- Hibernate only shows up when the system says it can hibernate. Lock, suspend, restart and power off are hidden when GNOME doesn't allow them.

## Settings

None.

Turn it off: `qryg plugin disable session`
