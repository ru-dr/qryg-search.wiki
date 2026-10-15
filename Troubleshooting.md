# Troubleshooting

Start with:

```bash
qryg doctor
qryg status
```

### Nothing happens on Super + Space
- **Not loaded yet:** after installing or updating, log out and back in, then run `qryg enable`.
- **Shortcut conflict:** `qryg doctor` lists anything else bound to the same keys, most often GNOME's keyboard-layout switching (`switch-input-source`). Move that, or pick another shortcut: `qryg shortcut ctrl+space`.

### `qryg: command not found`
The command is linked into `~/.local/bin`, which isn't on your `PATH`. Add it, or run `~/.local/bin/qryg`. The install script prints a reminder when this is the case.

### `qryg update` fails
- **"is not a git checkout":** `qryg` was installed some other way. Run the install line from [[Installation]] once, and `qryg update` works from then on.
- **"has local changes":** you edited files in the checkout (`~/.local/share/qryg-search/src` for the install script). Commit or stash them first.
- **"GitHub has no releases yet":** follow a branch instead, with `QRYG_REF=main` in the install line.

The release zip can't update itself. Install the new zip, or switch to the install script.

### The bar is invisible, or GNOME search breaks at login
An extension is hiding the Overview search, such as Just Perfection's **Search** option. `qryg doctor` warns about it. Turn it back on:

```bash
dconf write /org/gnome/shell/extensions/just-perfection/search true
```

QryG replaces the Overview search anyway, so nothing changes visually.

### A file I just made doesn't show up
Files directly in your home folder and the usual subfolders appear right away. Deeper paths wait for the daily plocate index. Refresh it now with `sudo updatedb`.

### No currency results
Check your internet connection. Rates are cached for 12 hours, and a failed fetch retries after 10 minutes. `qryg plugin enable currency` makes sure it's enabled. See [[Currency]].

### A source I don't want (contacts, calendar, …)
`qryg source off contacts`. See [[Search Sources]].

### A plugin doesn't load
It is listed under **Not loaded** in Preferences → Plugins, with the reason. Since 2.0 every plugin needs a `keyword` (prefix) and `examples` in its manifest, so older plugins may need both added. `qryg plugin validate ID` names what is missing, `qryg plugin test ID QUERY` runs it outside GNOME Shell, and `journalctl --user -f -o cat | grep qryg-search` shows its log. Fix the manifest, then `qryg plugin reload`. See [[Writing Plugins]].

### A plugin shows a warning in Preferences
It failed or timed out while running, and the warning shows the last error. A script plugin that stops answering is restarted. Check its log with the `journalctl` line above.

### A prefix does nothing
Word prefixes need a space: `f report`, not `freport`. Symbol prefixes like `>` and `=` work right away. `qryg keyword` lists the current prefixes, and `qryg doctor` reports two plugins sharing one. See [[Prefixes]].

### I don't know how to use a plugin
Type its prefix on its own, like `gen ` or `:`, to see its usage examples. `qryg plugin info ID` prints them too.

### Code changes don't apply
On Wayland, GNOME Shell only reloads extension code at login. Settings, styles and plugin reloads (`qryg plugin reload`) are live.

### Customisations look unchanged
Changes apply instantly, but only to the active style. `corner-radius` sets the card, and the bar, rows and preview follow it. Check `qryg style` and `qryg list`. `qryg doctor` warns if the style you picked no longer exists.

### My settings from an older version are gone
`qryg install` copies settings from QryG 1.1 over once, when the new settings are still empty. If that didn't happen, set them again with `qryg prefs` or `qryg set`.

### Clipboard button missing
Copyous isn't installed or enabled. `qryg doctor` shows this.

### Something is broken
Check the shell log for QryG errors:

```bash
journalctl --user -b -o cat | grep -iE 'qryg-search|JS ERROR'
```

Then [open an issue](https://github.com/ru-dr/qryg-search/issues) with the output of `qryg doctor`.

### Going back
```bash
qryg disable
qryg reset --all
```
