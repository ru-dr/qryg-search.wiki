# Installation

## Requirements

- GNOME Shell 48, 49, 50 or 51, on Wayland
- Python 3, for the `yags` CLI
- **Optional:** `plocate` for file search (preinstalled on Fedora), and Copyous for the clipboard filter

## Install from source

```bash
git clone https://github.com/ru-dr/yags.git
cd yags
./bin/yags install
```

This copies the extension to `~/.local/share/gnome-shell/extensions/yags@ru-dr`, compiles its settings schema, and links the `yags` command into `~/.local/bin`.

Wayland only loads new extensions at login, so **log out and back in**, then:

```bash
yags enable
yags doctor
```

`yags doctor` checks plocate, the clipboard manager, shortcut conflicts, and prefixes used by two plugins.

## Development install

```bash
./bin/yags install --link
```

This symlinks the checkout instead of copying it. Code changes still need a log out, but settings changes apply instantly.

## Updating

```bash
cd yags
git pull
./bin/yags install
```

Then log out and back in.

## Uninstalling

```bash
yags reset --all      # optional, clears settings
yags uninstall
```

## Coming from Spotlight

If the original `spotlight@nin` extension is installed, turn it off first. Both take over the same search box.

```bash
gnome-extensions disable spotlight@nin
```

`yags doctor` warns if both are on.
