# OsmSec

A dark monochrome theme for [Omarchy](https://omarchy.org/themes/), built on [Radix UI](https://www.radix-ui.com/colors) dark scales and paired with five 4K ouroboros wallpapers.

![OsmSec on Omarchy: btop, a neofetch terminal, and Neovim editing colors.toml](preview.png)

## Screenshots

Real captures of the theme running on Omarchy, with the theme's ouroboros wallpaper behind the desktop:

![The Omarchy menu open over the OsmSec desktop](screenshots/omarchy-menu.png)

## Install

```bash
omarchy theme install https://github.com/OsmSec/omarchy-osmsec-theme.git
omarchy theme set osmsec
```

If you already cloned or installed it earlier, pull updates with:

```bash
omarchy theme update
```

## Wallpapers

All five backgrounds are rendered at **3840×2160** and live in `backgrounds/`. Cycle through them with `omarchy theme bg next`, or pick one visually with `omarchy theme bg-switcher`.

| File | Description |
| --- | --- |
| `01-osmsec-ouroboros-ascii-4k.png` | Still-pose ASCII art of the ouroboros logo at full opacity on pure black |
| `02-osmsec-minimal-icon-4k.png` | Centered vector ouroboros icon on an obsidian vignette with faint hairlines |
| `03-osmsec-blueprint-grid-4k.png` | Tactical dot grid, orbit rings, degree ticks, and a subtle amber reticle |
| `04-osmsec-wordmark-dark-4k.png` | Full OsmSec wordmark on matte dark gray with hairline rules |
| `05-osmsec-amber-eclipse-4k.png` | Pure-white ouroboros icon over a soft amber eclipse halo |

## Palette

Every color comes from Radix UI's dark color scales. Surfaces and text stay strictly in `grayDark`, while the amber accent nods to the gold highlight on the OsmSec site.

| Role | Token | Hex |
| --- | --- | --- |
| Background | `grayDark.1` | `#111111` |
| Elevated surface | `grayDark.2` | `#191919` |
| Selection | `grayDark.4` | `#2a2a2a` |
| Muted / borders | `grayDark.8` | `#606060` |
| Dim text | `grayDark.9` | `#6e6e6e` |
| Secondary text | `grayDark.11` | `#b4b4b4` |
| Foreground | `grayDark.12` | `#eeeeee` |
| Accent | `amberDark.9` | `#ffc53d` |
| Red / bright | `redDark.9` / `11` | `#e5484d` / `#ff6369` |
| Yellow / bright | `amberDark.9` / `11` | `#ffc53d` / `#f1a10d` |
| Orange | `orangeDark.9` | `#f76b15` |
| Brown | `amber.11` | `#ab6400` |
| Green / bright | `greenDark.9` / `11` | `#30a46c` / `#4cc38a` |
| Cyan / bright | `cyanDark.9` / `11` | `#00a2c7` / `#00c2d7` |
| Blue / bright | `blueDark.9` / `11` | `#0090ff` / `#70b8ff` |
| Magenta / bright | `purpleDark.9` / `11` | `#8e4ec6` / `#d29dff` |

## Updating or customizing

Edit `colors.toml` to tweak any color token, then run `omarchy theme refresh`.
