<!-- SITHOND PROJECT README -->

<div align="center">

<sub>SITHOND / PROJECTS</sub>

<br>

<img src="assets/logo.svg" width="96" alt="shiki dusk logo">

# shiki dusk

**A dark theme for ShikiRIP and Shiki: violet dusk and a warm lamp glow under the cursor.**

[![Release](https://img.shields.io/github/v/release/SitHond/shikimori-theme-dusk?style=flat-square&color=A39AF5&label=release)](https://github.com/SitHond/shikimori-theme-dusk/releases)
[![Stars](https://img.shields.io/github/stars/SitHond/shikimori-theme-dusk?style=flat-square&color=A39AF5)](https://github.com/SitHond/shikimori-theme-dusk/stargazers)
![Status](https://img.shields.io/badge/status-active-6FAE83?style=flat-square)

<br>

[![Website](https://img.shields.io/badge/Website-sithond.com-14151B?style=for-the-badge&logo=firefoxbrowser&logoColor=white)](https://sithond.com)
[![Discord](https://img.shields.io/badge/Join_Community-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/GdQ68QhWaB)
[![Download](https://img.shields.io/badge/Download-Releases-14151B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SitHond/shikimori-theme-dusk/releases/latest)

<br>

[Overview](#overview) ·
[Features](#features) ·
[Installation](#installation) ·
[Palette](#palette) ·
[Troubleshooting](#troubleshooting) ·
[Community](#community)

[English](README.md) · [Русский](README.ru.md)

</div>

---

## Overview

A dark theme for [ShikiRIP](https://shiki.rip) and [Shiki](https://shikimori.io): violet dusk, a warm lamp glow under the cursor and cool blue accents. Works on desktop and mobile and installs as a single style in the site's appearance settings. Current version: **v0.4.1**.

<table>
  <tr>
    <td valign="top"><img src="docs/img/anime.jpg" alt="Anime page on desktop"></td>
    <td valign="top" width="300"><img src="docs/img/phone.jpg" width="290" alt="Anime page and home page on a phone"></td>
  </tr>
</table>

| Home | Catalog with filters |
| --- | --- |
| ![Home](docs/img/home.jpg) | ![Catalog](docs/img/catalog.jpg) |

![Profile](docs/img/profile.jpg)

## Features

- **Dusk background.** Soft patches of moonlight, blue and warm light with a vignette at the edges. You can set your own wallpaper.
- **Warm hover.** Links, buttons and tags light up in the lamp color under the cursor. On phones the feedback appears on tap.
- **No light spots.** The menu, search, dialogs, tooltips, editor, player, catalog filters, lists, profile and home page are all recolored, including blocks that exist only on ShikiRIP.
- **Phones.** All colors work at any screen width, not just on wide screens.
- **One palette.** About twenty colors; the theme computes the other shades itself. Change `--accent` and everything violet is recolored.

## Installation

### Requirements

- An account on [ShikiRIP](https://shiki.rip) or [Shiki](https://shikimori.io). The sites are in Russian; menu names below are given with the original Russian labels.

### Download

1. Open your profile → «Настройки» (Settings) → «Внешний вид сайта» (Site appearance).
2. Open the [site.css](https://github.com/SitHond/shikimori-theme-dusk/blob/v0.4.1/site.css) file, copy it **in full** (the copy button above the code on the right) and paste it into the style field, replacing what was there.
3. Click «Сохранить» (Save) and reload the page (Ctrl+Shift+R; on a phone, a cache-bypassing reload if available).

The key parts of site.css are two import lines and the palette block («Палитра»):

```css
@import url("https://css-club.web.app/css/CodeMirror_dark.css");
@import url("https://raw.githubusercontent.com/SitHond/shikimori-theme-dusk/v0.4.1/css/part_01.css");
```

### Updating

When a new version is out, replace `v0.4.1` in the `@import` line with the new number from the [Releases](https://github.com/SitHond/shikimori-theme-dusk/releases) page. Your palette, if you changed it, stays as is.

### Build from source

```bash
git clone https://github.com/SitHond/shikimori-theme-dusk.git
cd shikimori-theme-dusk
python3 tools/build.py        # joins the src/ modules into css/part_NN.css
python3 tools/quick_check.py  # checks the result against the site's CSS filter
```

## Palette

![Theme palette](docs/img/palette.svg)

Colors are changed in the palette block («Палитра») at the end of your style (it comes with site.css). Each color is three numbers R, G, B separated by commas, e.g. `128, 100, 210`. Any color picker will give you the numbers.

Don't remove the first two lines of the block (`@media` and `html:root`): without them the site applies the colors only on wide screens and phones are left out.

| Variable | What it changes |
| --- | --- |
| `--accent` | main violet: buttons, row highlight, selection |
| `--accent-2` | light violet: icons, nicknames, anime and news titles |
| `--link` | links |
| `--lilac` | headings |
| `--warm` / `--warm-2` | links and buttons under the cursor — the “lamp light” |
| `--lamp` | warm stripe to the left of block headings |
| `--cyan` | field focus, checkmarks, the second progress bar |
| `--bg` / `--page` | background behind the page / the page column |
| `--panel` / `--surface` | dropdowns and search / dialogs and tooltips |
| `--bg-image` | your wallpaper: `url("https://…/picture.jpg");` or `none` |
| `--bg-dim` | wallpaper dimming: `0` — bright, `1` — fully dark |
| `--text` / `--text-2` / `--text-3` | primary, secondary and muted text |

### Example: sea night

Paste this block at the very end of your style (or use it to replace the values in the palette). Left — the theme as is, right — with this example.

```css
@media screen and (min-width: 1px) {
  html:root {
    --accent: 46, 150, 140;
    --accent-2: 96, 210, 190;
    --link: 120, 214, 200;
    --lilac: 200, 240, 232;
    --warm: 255, 196, 120;
    --lamp: 190, 130, 60;

    --bg: 6, 14, 16;
    --page: 9, 19, 22;
    --panel: 12, 24, 28;
    --panel-2: 15, 30, 35;
    --surface: 14, 27, 31;
    --field: 8, 18, 21;
    --deep: 6, 13, 15;
    --line-tint: 140, 220, 205;

    --text: 220, 238, 234;
    --text-2: 170, 196, 190;
    --text-3: 120, 146, 140;
  }
}
```

![Comparison: default theme and “sea night”](docs/img/compare.jpg)

### Your own wallpaper

```css
@media screen and (min-width: 1px) {
  html:root {
    --bg-image: url("https://example.com/wallpaper.jpg");
    --bg-dim: .6;
  }
}
```

The image link must not contain the `@` character, or the site strips it. If text is hard to read, increase `--bg-dim`.

### Your own posters

Replace the poster of a character, anime or manga on cards, in favourites, collections and tooltips. No extra `@import` is needed. Add this at the very end of your style, one block per poster:

```css
@media screen and (min-width: 1px) {
  [href*="characters/184947-"] {
    --show-default: 0;
    --custom-image: url("https://example.com/poster.jpg");
  }
}
```

- Right-click the card, copy the link address and take the path with the ID: `/characters/184947-frieren` → `characters/184947-`. Keep the trailing hyphen, otherwise `characters/1` also matches `characters/11` and `characters/186`.
- Titles work the same way (`animes/…-`, `mangas/…-`), but the card link may have a letter before the ID that the page address lacks: `animes/z121-`. Copy it as is.
- `--show-default: 0` hides the original poster, `--custom-image` sets the new one. Both lines are required.
- Optional: `--custom-settings` (position / size, `center top / cover` by default), `--custom-image-ratio`, `--custom-images-radius`.
- The large poster on the character or title page itself is not replaced.

## Troubleshooting

**The theme didn't load or the old one is still there.** Reload the page with a cache bypass (Ctrl+Shift+R). If the site says «Не удалось импортировать» (import failed), open the [style cache reset](https://shiki.rip/tests/reset_styles_cache), paste the link from the message there, save the style again and reload the page.

**Colors didn't change on the phone but are fine on desktop.** Make sure your settings are still wrapped in `@media screen and (min-width: 1px)` and `html:root`, as in the examples.

**A light spot is left somewhere.** Open an [issue](https://github.com/SitHond/shikimori-theme-dusk/issues) with a screenshot and a link to the page — it will be fixed in the next version.

## Documentation

The documents are in Russian.

| Resource | Description |
| :--- | :--- |
| [AGENTS.md](AGENTS.md) | Module layout, build, release process, the site's CSS filter rules |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Theme architecture and version history |

## Technologies

![CSS](https://img.shields.io/badge/CSS-14151B?style=flat-square&logo=css&logoColor=A39AF5)
![Python](https://img.shields.io/badge/Python-14151B?style=flat-square&logo=python&logoColor=A39AF5)
![Playwright](https://img.shields.io/badge/Playwright-14151B?style=flat-square&logo=playwright&logoColor=A39AF5)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-14151B?style=flat-square&logo=githubactions&logoColor=A39AF5)

## Community

<div align="center">

### SitHond Community

**All projects. One community.**

The central community for all SitHond projects,
experiments, software, and games.

Discuss development, suggest new features,
get help, share feedback, and follow future releases.

[![Join Discord](https://img.shields.io/badge/Join_the_Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/GdQ68QhWaB)

[Website](https://sithond.com) ·
[GitHub](https://github.com/SitHond) ·
[Discord](https://discord.gg/GdQ68QhWaB)

</div>

## Contributing

Contributions, suggestions, and feedback are welcome.

- Report bugs through [GitHub Issues](https://github.com/SitHond/shikimori-theme-dusk/issues).
- Discuss ideas in the Discord community.
- Read [AGENTS.md](AGENTS.md) before making changes: the theme is built from `src/` modules and the site runs CSS through a strict filter.

## Acknowledgements

The repository layout — modules, building in parts and emulating the site's filter — follows the [shiki glass](https://github.com/Hikisey/shikimori-theme) theme by [Hikisey](https://github.com/Hikisey).

Custom posters use the variables of SHIKIMORI: Custom Posters by grin3671 (MIT). Thanks to Hikkanadze for the report.

---

<div align="center">

<sub>PART OF THE SITHOND ECOSYSTEM</sub>

### sithond.

**Simple by design. Built with curiosity.**

[Website](https://sithond.com) ·
[GitHub](https://github.com/SitHond) ·
[Discord](https://discord.gg/GdQ68QhWaB)

<sub>Made with curiosity by SitHond.</sub>

</div>
