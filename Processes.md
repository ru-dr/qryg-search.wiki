# Processes

Find your own processes and stop them. `Enter` asks a process to quit, **Force kill** ends it.

| | |
|---|---|
| Prefix | `kill` (with a space) |
| Without the prefix | No, processes only show up after `kill` |
| Plugin id | `processes` |

## Examples

| Type | What it does |
|---|---|
| `kill firefox` | Find your processes. `Enter` asks one to quit |
| `kill` | Your processes, by memory use |

Typing `kill ` alone shows these examples first, then your processes, the ones using the most memory first.

## Searching

Type a process name, program name, part of its command line, or a PID. Exact names rank first, then names that start with what you typed. Up to 30 processes are shown.

Each row shows the process name, its PID, its memory use and, when it belongs to an app, the app's name and icon. The preview shows the full command line, the parent PID, memory and thread count.

## Stopping a process

| Key or button | Action |
|---|---|
| `Enter` | Send `SIGTERM`, which asks it to quit and save its work |
| Force kill (SIGKILL) | Send `SIGKILL`, which ends it at once |
| Copy PID | Copy the process id |

A notification says what was sent. If the process has already ended, or its PID now belongs to a different process, nothing is sent.

## What is never listed

- Processes of other users, and kernel threads. Only your own processes are shown, so nothing here needs `sudo`.
- Processes that would end or break your session: GNOME Shell and its helper services, `gnome-session`, `systemd`, D-Bus, Xwayland, PipeWire, WirePlumber, GDM, Mutter and the GNOME keyring.

## Settings

None.

Turn it off: `qryg plugin disable processes`
