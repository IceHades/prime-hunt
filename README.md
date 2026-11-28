# Prime Hunt Planner

**Live:** https://icehades.github.io/prime-hunt/ · [All tools](https://icehades.github.io/)

A lightweight web tool for Warframe players to plan their Prime farming.
Pick the Prime sets you want, tick off the parts you already own, and instantly see which relics you still need, whether they can currently be farmed, and which Void Fissures are open right now.

> **Disclaimer:** This is an unofficial fan project. It is not affiliated with, endorsed, sponsored or approved by Digital Extremes Ltd.
> Warframe and all related names, content and materials are trademarks and/or copyrights of Digital Extremes Ltd.
> No official logos or game assets are used.

### Storage

Everything is stored in your Browser.

> [!WARNING]
> **Your wishlist lives only in your browser.**
> Clearing your browsing history or site data, or using private/incognito mode, **permanently deletes your list**.
> It is not synced between devices or browsers, and there is no server-side backup.

## Features

- **Prime set search**: find any Prime set that drops from relics
- **Wishlist with progress**: track owned parts per set, with a progress bar
- **Relic overview per part**: every relic containing the part, with rarity and drop chance for the selected refinement (Intact, Exceptional, Flawless, Radiant)
- **Farmable or vaulted**: shows where a relic currently drops (planet, node, mission type, rotation) or marks it as vaulted
- **Best relics right now**: ranks relics by how many of your missing parts they contain
- **Active Void Fissures**: grouped by tier, with time remaining and Steel Path / Railjack tags
- **Multilingual**: English by default, German available via the language switch (your choice is remembered)
- **Offline fallback**: the last loaded dataset is cached, and data can also be imported by hand

## How it works

The whole site is a single static `index.html`. There is no build step, no backend and no dependencies.

### Request rate

The page is designed to keep the load on the WFCD servers low:

- **Drop data** (relics and mission rewards, about 3.5 MB together) is fetched **at most once every 24 hours** per browser. In between, the copy saved in `localStorage` is used. The browser's HTTP cache is allowed as well.
- **Fissures** (a few KB) are fetched on page load and refreshed **every 5 minutes** while the tab is visible. Hidden tabs make no requests.
- **Retry live** in the _Load data_ dialog forces a full refresh.
  If the live requests fail, the page uses the last cached dataset, however old. You can also load the data by hand with the **Load data** dialog: paste the JSON or pick a saved `.json` file.

### Data sources

All game data comes from the community project [WFCD](https://github.com/WFCD) ([warframestat.us](https://docs.warframestat.us)):

| Data                                 | Endpoint                                                  |
| ------------------------------------ | --------------------------------------------------------- |
| Relic contents                       | `https://drops.warframestat.us/data/relics.json`          |
| Mission rewards (farmable / vaulted) | `https://drops.warframestat.us/data/missionRewards.json`  |
| Active fissures                      | `https://api.warframestat.us/pc/fissures?language=<lang>` |

A relic counts as **farmable** if it appears in the regular (non-event) mission rewards. Otherwise it counts as **vaulted**.

If the live requests fail, the page uses the last cached dataset. If there is none, it shows clearly labelled sample data. You can also load the data by hand with the **Load data** dialog: paste the JSON or pick a saved `.json` file.

## Privacy

- Full privacy policy (English and German): https://icehades.github.io/privacy.html
- No cookies, no tracking, no analytics.
- No external fonts or CDNs.
- All tools store your data only in your browser. Each tool has a **Backup** button to export and import your data as a file.

## Credits

- Built with the help of [Claude](https://claude.ai) by Anthropic

- Game data: [Warframe Community Developers (WFCD)](https://github.com/WFCD)
- Warframe © Digital Extremes Ltd.

## Contact

Questions, bug reports or feedback? Reach me at icehades@pm.me
or open an [issue](https://github.com/IceHades/prime-hunt/issues).

**Rights holders:** If you are a rights holder (e.g. Digital Extremes or the maintainers
of one of the data sources) and do not want your content or data used in this project,
please contact me at the address above. I will remove or change the affected content promptly.

## License

The source code of this project is released under the [MIT License](LICENSE).
This license covers only the code in this repository. It does not cover Warframe, its names or any content owned by Digital Extremes Ltd.
