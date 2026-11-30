# Omasim theme for Omarchy

![Omasim](preview.png)

A dark Omarchy theme whose wallpaper is alive: six particle formations (Ocean Grid,
Dipole Field, Breathing Lattice, Fibonacci Pulse, Star Tunnel and Hypernova) drawn in
real time by [Omasim](https://github.com/D-Molohon/omasim), with window borders and the
bar following the colours on screen. The palette comes from the formations: teal, violet,
magenta, green and a white-hot core on near-black.

## Install

```sh
omarchy theme install https://github.com/D-Molohon/omarchy-omasim-theme
```

Then pick **Omasim** under Style > Theme.

On its own the theme works like any other, with a still of each formation as its
backgrounds. To make it move, install [Omasim](https://github.com/D-Molohon/omasim) and
give the theme its formations:

```sh
curl -LO https://github.com/D-Molohon/omasim/releases/download/v1.0.4/omasim-1.0.4-1-x86_64.pkg.tar.zst
sudo pacman -U omasim-1.0.4-1-x86_64.pkg.tar.zst
omasim init omasim
```

`omasim init` adds the formations, puts Omasim's widget in the bar, makes it the
screensaver and starts the wallpaper.

See [Omasim's README](https://github.com/D-Molohon/omasim) for the bar widget, the
screensaver and the settings.

## What's in it

| Path | |
|---|---|
| `colors.toml`, `icons.theme` | The palette and icons (Yaru prussian green) |
| `backgrounds/` | A still of each formation, shown when Omasim isn't running or is paused |
| `live/omasim.toml` | Each formation's camera, used once `omasim init` adds the formations |
| `unlock.png`, `preview.png` | The boot screen logo and the theme picker's preview |

The theme itself carries no code: the formations come with Omasim.

## Notes

This is heavily vibe-coded to be decent for my 11th gen Intel XPS. If you have issues and have Claude troubleshoot it, I'm going to have Claude review the PR lol

## Licence

MIT, see [LICENSE](LICENSE). The boot logo is Omarchy's wordmark, recoloured as every
Omarchy theme does.
