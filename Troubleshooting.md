# Troubleshooting

Start with:

```bash
yags doctor
yags status
```

### Nothing happens on Super + Space
- **Not loaded yet:** after installing or updating, log out and back in, then run `yags enable`.
- **Shortcut conflict:** `yags doctor` lists anything else bound to the same keys, most often GNOME's keyboard-layout switching (`switch-input-source`). Move that, or pick another shortcut: `yags shortcut ctrl+space`.

### The bar is invisible, or GNOME search breaks at login
An extension is hiding the Overview search, such as Just Perfection's **Search** option. Turn it back on:

```bash
dconf write /org/gnome/shell/extensions/just-perfection/search true
```

yags replaces the Overview search anyway, so nothing changes visually.

### A file I just made doesn't show up
Files directly in your home folder and the usual subfolders appear right away. Deeper paths wait for the daily plocate index. Refresh it now with `sudo updatedb`.

### No currency results
Check your internet connection. Rates are cached for 12 hours, and a failed fetch retries after 10 minutes. `yags feature on currency` makes sure it's enabled.

### A source I don't want (contacts, calendar, …)
`yags provider off contacts`. See [[Search Sources]].

### Customisations look unchanged
Changes apply instantly, but only to the active style. `corner-radius` sets the card, and the bar, rows and preview follow it. Check `yags style` and `yags list`.

### Clipboard button missing
Copyous isn't installed or enabled. `yags doctor` shows this.

### Something is broken
Check the shell log for yags errors:

```bash
journalctl --user -b -o cat | grep -iE 'yags|JS ERROR'
```

Then open an issue with the output of `yags doctor`.

### Going back
```bash
yags disable
yags reset --all
```
