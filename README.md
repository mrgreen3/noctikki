# Noctikki

A bar-less desktop for MangoWM + Noctalia v5. A small floating bar shows tags,
time, date, tray and a few icons, only when you want it.

- Changing tag shows it for 3 seconds (`show_for` in the script).
- Menu or Super+B pins it open; press again to hide.
- It reserves no space, so windows never move.

## Needs
MangoWM (`mmsg`), Noctalia v5, `jq`, `flock`.

## Install
1. Copy `noctikki` to `~/scripts/` and make it executable.
2. Append `noctalia.toml` to `~/.config/noctalia/config.toml`.
3. Add the lines in `mango.conf` to your Mango config, replacing `YOU`.
4. To go bar-less, add `enabled = false` under `[bar.default]`.

`noctalia.toml` uses my local `omarchy-*` and `mic` widgets, which are not
included. Use `workspaces`, `volume` and `network` instead, and drop `mic`.
