# Noctikki

*Switch tags and see where you are; the rest of the time, no bar.*

![The Noctikki mini-bar](screenshot.png)

A bar-less desktop for MangoWM + Noctalia v5. A small floating bar shows tags,
time, tray and a few icons, only when you want it.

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
included. Use `workspaces` and `volume` instead, and drop `mic`.

## The bar
Tags, time (date on hover), mic, tray, volume, weather (icon only) and a system
monitor icon that opens Noctalia's System panel. Weather needs a location set in
Noctalia.

The bar has a 2px `primary` border. To give Noctalia's panels the same colour,
set `border_color = "primary"` under `[shell.panel]`.
