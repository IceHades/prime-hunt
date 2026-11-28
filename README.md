# Prime Hunt Planner

A lightweight web tool for Warframe players to plan their Prime farming.
Pick the Prime sets you want, tick off the parts you already own, and instantly see which relics you still need, whether they can currently be farmed, and which Void Fissures are open right now.

> **Disclaimer:** This is an unofficial fan project. It is not affiliated with, endorsed, sponsored or approved by Digital Extremes Ltd.
> Warframe and all related names, content and materials are trademarks and/or copyrights of Digital Extremes Ltd.
> No official logos or game assets are used.

## Features

- **Prime set search**: find any Prime set that drops from relics
- **Wishlist with progress**: track owned parts per set, with a progress bar
- **Relic overview per part**: every relic containing the part, with rarity and drop chance for the selected refinement (Intact, Exceptional, Flawless, Radiant)
- **Farmable or vaulted**: shows where a relic currently drops (planet, node, mission type, rotation) or marks it as vaulted
- **Best relics right now**: ranks relics by how many of your missing parts they contain
- **Active Void Fissures**: grouped by tier, with time remaining and Steel Path / Railjack tags
- **Multilingual**: follows the browser language (German and English; everything else falls back to English), with a manual language switch
- **Offline fallback**: the last loaded dataset is cached, and data can also be imported by hand

## How it works

The whole site is a single static `index.html`. There is no build step, no backend and no dependencies.

### Data sources

All game data comes from the community project [WFCD](https://github.com/WFCD) ([warframestat.us](https://docs.warframestat.us)):

| Data | Endpoint |
|---|---|
| Relic contents | `https://drops.warframestat.us/data/relics.json` |
| Mission rewards (farmable / vaulted) | `https://drops.warframestat.us/data/missionRewards.json` |
| Active fissures | `https://api.warframestat.us/pc/fissures?language=<lang>` |

A relic counts as **farmable** if it appears in the regular (non-event) mission rewards. Otherwise it counts as **vaulted**.

If the live requests fail, the page uses the last cached dataset. If there is none, it shows clearly labelled sample data. You can also load the data by hand with the **Load data** dialog: paste the JSON or pick a saved `.json` file.

### Storage

Everything is stored in the visitor's browser via `localStorage`. Nothing is sent to or stored on a server operated by this project.

| Key | Contents |
|---|---|
| `pjp-v1` | Wishlist, owned parts, selected refinement, language |
| `pjp-data` | Cached copy of the last loaded relic and mission data |

Clearing the browser's site data resets the planner.

## Running locally

Download or clone the repository and open `index.html` in a browser:

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
xdg-open index.html   # Linux; on macOS use `open`, on Windows just double-click
```

Some browsers restrict network requests from `file://` pages. If live data does not load, serve the folder with a local web server instead:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deployment

Any static host works. For GitHub Pages:

1. Push `index.html` to the repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. The site will be available at `https://<your-username>.github.io/<repo-name>/`.

## Adding a language

1. Add a new block to the `T` object in `index.html` (copy the `en` block and translate the values).
2. Add a matching `<option>` to the `#lang` select.

Missing keys automatically fall back to English. Item names stay in English because the drop data is only available in English.

## Privacy

- No cookies, no tracking, no analytics.
- No external fonts or CDNs. The site uses the fonts already installed on the device.
- The visitor's browser requests data directly from warframestat.us, so that service receives the visitor's IP address as part of a normal web request.

## Credits

- Game data: [Warframe Community Developers (WFCD)](https://github.com/WFCD)
- Warframe © Digital Extremes Ltd.
