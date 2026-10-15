# Installation

QryG Search is not on extensions.gnome.org yet. Install it from GitHub with one of the ways below.

> **Coming from yags?** This project used to be called yags. QryG Search is a separate extension (`qryg-search@ru-dr`), so remove the old one first with `gnome-extensions uninstall yags@ru-dr`. Its settings and files are not carried over.

## Requirements

- GNOME Shell 48, 49, 50 or 51, on Wayland
- `git`, `python3`, `gnome-extensions` and `glib-compile-schemas`, for the install script and the `qryg` CLI
- **Optional:** `plocate` for file search (preinstalled on Fedora), and the Copyous extension for clipboard history

## Install with one line

```bash
curl -fsSL https://raw.githubusercontent.com/ru-dr/qryg-search/main/install.sh | bash
```

This downloads the latest release to `~/.local/share/qryg-search/src`, installs the extension to `~/.local/share/gnome-shell/extensions/qryg-search@ru-dr`, compiles its settings schema, and links the `qryg` command into `~/.local/bin`. The script is short, so read [`install.sh`](https://github.com/ru-dr/qryg-search/blob/main/install.sh) first if you like. If `~/.local/bin` is not on your `PATH`, it tells you.

To follow the `main` branch instead of releases:

```bash
curl -fsSL https://raw.githubusercontent.com/ru-dr/qryg-search/main/install.sh | QRYG_REF=main bash
```

`QRYG_REF` also takes a tag, such as `v2.1.0`. Running the line again updates the same checkout.

Wayland only loads new extensions at login, so **log out and back in**, then:

```bash
qryg enable
qryg doctor
```

`qryg doctor` checks plocate and its index, the clipboard manager, shortcut conflicts, prefixes used by two plugins, a missing custom style, and extensions that hide the Overview search.

## Install from a clone

```bash
git clone https://github.com/ru-dr/qryg-search.git
cd qryg-search
./bin/qryg install
```

This copies the checkout to the extensions folder, compiles the schema and links `qryg` into `~/.local/bin`. Log out and back in, then run `qryg enable`.

### Development install

```bash
./bin/qryg install --link
```

This symlinks the checkout instead of copying it. Code changes still need a log out, but settings, styles and plugin reloads apply instantly. See [[Development]].

## Install the release zip

Each [GitHub release](https://github.com/ru-dr/qryg-search/releases) has a `qryg-search@ru-dr.shell-extension.zip`:

```bash
gnome-extensions install --force qryg-search@ru-dr.shell-extension.zip
```

Log out and back in, then `gnome-extensions enable qryg-search@ru-dr`. The zip has the extension and its preferences window, but not the `qryg` CLI, and `qryg update` can't update it. Use the install line above if you want those.

## Updating

If you installed with the one-line script:

```bash
qryg update --check    # is there a newer release?
qryg update            # install it
```

`qryg update` fetches the checkout in `~/.local/share/qryg-search/src`, moves it to the newest release (or the newest commit, when you follow a branch like `main`) and reinstalls. It refuses if the checkout has local changes. Running the install line again does the same.

From your own clone, `qryg update` works the same way on that clone. Or update it yourself:

```bash
cd qryg-search
git pull
./bin/qryg install
```

Then log out and back in.

### From QryG 1.1

Version 2.0 moved the settings to the `org.gnome.shell.extensions.qryg-search` schema. `qryg install` (and so `qryg update` and the install script) copies your 1.1 settings over once.

## Uninstalling

```bash
qryg reset --all      # optional, clears settings
qryg uninstall
```

`qryg uninstall` turns the extension off, removes it from the extensions folder and removes the `qryg` link. Settings are kept unless you reset them first. Your styles, bookmarks and plugins stay in `~/.config/qryg-search` and `~/.local/share/qryg-search`, and the install script's checkout stays in `~/.local/share/qryg-search/src`. Delete those folders if you want them gone too.

## Coming from Spotlight

If the original `spotlight@nin` extension is installed, turn it off first. Both take over the same search box.

```bash
gnome-extensions disable spotlight@nin
```

`qryg doctor` warns if both are on.
