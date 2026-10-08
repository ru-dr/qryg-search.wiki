# Shell

Prefix with `>` to run shell commands. The space is optional (`>pwd` works). The shell never runs without its prefix.

```
> pwd
> ls ~/Downloads
> git status
> df -h
```

## Rows

| Row | Action |
|---|---|
| The command | `Enter` runs it in your terminal, and the terminal stays open afterwards |
| Copy output | Copies the live output (only when there is output) |
| Run in the background | Runs it with no window |

Commands run from your home folder. The terminal is auto-detected (ptyxis, kgx, gnome-terminal, kitty, alacritty, foot, wezterm, konsole, xterm). Pick one with:

```bash
yags plugin config shell terminal kitty    # or: yags set terminal kitty
```

## Live output

Some commands show their output **as you type**, in the row subtitle and in the preview pane, together with the exit code.

Only commands on the allowlist run live. The default allowlist is:

```
pwd  ls  date  cal  whoami  id  hostname  uname  uptime  df  free  lsblk
lscpu  nproc  which  echo  ps  ip addr  ip route  git status  git log
```

An entry matches the first words of the command, so `git status` allows `git status --short` but not `git stash`.

### Safety

Running commands while you type is risky: on the way to typing `> rm -rf build` you pass through `> rm -rf b`. Live previews are therefore restricted:

- Previews **run without a shell**. The line is split into arguments and run directly, so globs, pipes, redirects, `$(…)`, zsh qualifiers and aliases do nothing.
- Anything containing `; | & < > $ ( ) { } [ ] * ? = ! # % ^`, a backtick, or `sudo` **never runs live**.
- Arguments like `-o`, `--output`, `--exec`, `--config` and `-c` block the preview.
- Each preview stops after **2 seconds** or **6000 characters**, and the process is killed.
- Everything else shows "Enter to run" and only runs when you press `Enter`.

Change the list, carefully:

```bash
yags plugin config shell preview-commands 'pwd, ls, date, git status'
```

Turn live output off:

```bash
yags plugin config shell live-preview off
```

These settings are also under Shell in Preferences → Plugins.

## Command bookmarks

Save commands you run often as [[Bookmarks]]: `*+ disk usage > df -h`.
