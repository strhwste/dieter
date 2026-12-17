<div align="center">

# Dieter

**A Dieter Rams inspired theme for Home Assistant.**

*Less but better — a Braun-inspired palette of muted greens, warm neutrals and Rams yellow, built for calm, legible dashboards.*

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Strhwste&repository=dieter&category=Theme)
[![GPL v3](https://img.shields.io/badge/license-GPL--3.0-green.svg)](LICENSE)
[![Home Assistant 2026](https://img.shields.io/badge/Home%20Assistant-2026.x-18bcf2.svg)](https://www.home-assistant.io)

</div>

---

## Screenshots

| Light | Dark |
| --- | --- |
| ![Dieter Light](docs/Dashboard-Light.png) | ![Dieter Dark](docs/Dashboard-dark.png) |

### Dark theme, component detail

![Dark theme buttons](docs/dieter-dark-buttons.png)
![Dark theme dropdown](docs/dieter-dark-dropdown.png)

---

## Themes

| Theme | Character |
| ----- | --------- |
| `dieter-dark` | Pure-black canvas, muted-green accents, Rams yellow highlights. |
| `dieter-light` | Warm off-white canvas, charcoal text, the same green/yellow accents. |
| `dieter-authentic` | Braun-era cream and olive with orange highlights — the most "vintage" of the three. |
| `dieter-3d` | Depth variant: raised cards, hairline borders and soft shadows over the black canvas. |

All three are tuned for the **2026 Home Assistant frontend** (Web Awesome components), so dropdowns, secondary buttons, dialogs and popups keep proper contrast in every theme.

---

## Compatibility

This release restores full visibility of the new Web Awesome UI elements on Home Assistant **2025.12 → 2026.x**.

Earlier revisions of the dark theme left the frontend's `ha-color-*` semantic tokens undefined, which made the redesigned **dropdowns, secondary buttons and dialogs** fall back to light-theme defaults — light-grey boxes and invisible labels on a black canvas. The theme now defines the complete dark semantic layer (surfaces, neutral/primary/danger/success/warning fills, borders and text), so every control renders with the intended Dieter Rams palette.

### Typography

Dieter requests *Work Sans* (primary), *IBM Plex Sans* (secondary) and a monospace companion.
Home Assistant doesn't ship these faces, so without setup they gracefully fall back to your
system fonts — nothing breaks.

For the exact typeface, use **[Home Assistant Custom Fonts](https://github.com/etoyuni/homeassistant-customfonts)**
(MIT, HACS): it injects fonts into every Web Component / Shadow DOM, which a theme alone cannot do.

Two ways to feed it:

1. **Google Fonts** — paste a fonts.google.com CSS URL, or pick a preset.
2. **Repo-hosted woff2** — subset files ship in [`fonts/`](fonts/README.md) under the SIL Open
   Font License 1.1; paste their jsDelivr URL into **Font File URL**, e.g.
   `https://cdn.jsdelivr.net/gh/strhwste/dieter@main/fonts/work-sans-latin-400-normal.woff2`

Recommended stack (all OFL, see [`fonts/README.md`](fonts/README.md) for links & license):

| Role | Family |
| ---- | ------ |
| Primary | Work Sans |
| Secondary | IBM Plex Sans |
| Code / mono | IBM Plex Mono |

---

## Installation

### Via HACS (recommended)

1. Add the theme directory to your `configuration.yaml` (a reboot is required):

   ```yaml
   frontend:
     # ... your existing configuration ...
     themes: !include_dir_merge_named themes
     # ...
   ```

2. Open **HACS** and search for **Dieter**.
3. Open the **Dieter** theme and press **Install**.
4. Call the service **`frontend.reload_themes`** (Settings → Devices & Services → System → Restart, or trigger the service directly).
5. Pick **Dieter** under **Settings → Dashboard → Themes**.

### Manual

Copy `themes/dieter.yaml` into your `themes/` directory and follow the same reload steps.

---

## Support

If Dieter keeps your dashboards calm, you can keep the lights on:

[![Buy Me A Coffee](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://buymeacoffee.com/strhwste)

---

## License

Released under the **GNU GPL v3** — see [LICENSE](LICENSE).