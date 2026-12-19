# Barotrauma Save Editor (v1.9.2)

A single-file, client-side save editor for **Barotrauma** (`1.x` to `1.15+`, including the free Companion Update and **Home & Harbor DLC**). Everything runs locally in your browser; your save files are never uploaded anywhere.

> [!WARNING]
> **Back up your saves before editing.** Keep a copy of your `.save` and `*_CharacterData.xml` files before overwriting anything.

## Usage

### Web Version
Open the hosted page in any modern browser (Chrome, Edge, Firefox, Brave, or Safari 16.4+) and drop your `.save` file onto the window. In Multiplayer, drop both `YourCampaign.save` and `YourCampaign_CharacterData.xml` together.

### Local Offline Copy
Only a downloaded local copy can be opened and used without an internet connection. The web version processes saves locally in your browser, but still needs internet to load the page.

1. Open **Settings** (gear icon in the top right) and click **Download Bundle (.zip)** to save `barotrauma-save-editor.html`, `README.md`, and `LICENSE`.
2. Unzip the folder and open `barotrauma-save-editor.html` locally whenever you want to use it offline.

## What You Can Edit

- **Archives & Submarines:** Unpack and repack `.save` archives directly in the browser, and inspect or edit embedded `.sub` files.
- **Campaign & Economy:** Ship Bank (`<Wallet>`), difficulty presets, Jovian Radiation, owned subs, unlocked recipes, submarine pets, SP/MP conversion, and **Campaign Transplant** (move your sub, `.sub` locker contents, upgrades, bank, and crew onto a fresh map save).
- **Shipyard Upgrades:** All 12 upgrade categories, tier and class caps, a live Crush Depth estimate, and automatic metadata syncing for Mechanic `Retrofit` and `Iron Storm`.
- **Europa Map:** Pan and zoom across all 6 biomes, move your sub, rename outposts (`rawName`), reveal the map, unlock biome gates, activate beacons, toggle missions, respawn dead NPCs, or reset a visited station to unvisited.
- **Stores & Cargo:** Edit outpost `<store>` inventory and `<lifetimestock>`, and queue cargo deliveries with `deliverimmediately="false"` so items spawn reliably.
- **Players & Crew:** Edit Multiplayer `CharacterData.xml` and SP/AI crew (wallets, XP levels, skills, talents, limb wounds, nested containers, and Copy/Import Player XML). Smart Heal clears wounds and negative debuffs while keeping positive buffs like `highmorale`, `husksymbiosis`, genes, and custom mod buffs.
- **Home & Harbor DLC:** Content that requires Home & Harbor (The Descendants faction, 4 Descendants subs, `merchantdescendants`, and DLC plugin XML blocks) is marked with `[H&H DLC]` tags.
- **Interface:** 6 color themes, a CRT scanline toggle, 35-step Undo/Redo, `Ctrl+K` Quick Jump, and an optional tutorial.

## Save File Locations

| Platform | Singleplayer | Multiplayer |
| --- | --- | --- |
| **Windows** | `%LocalAppData%\Daedalic Entertainment GmbH\Barotrauma` | `%LocalAppData%\Daedalic Entertainment GmbH\Barotrauma\Multiplayer` |
| **Linux** | `~/.local/share/Daedalic Entertainment GmbH/Barotrauma` | `~/.local/share/Daedalic Entertainment GmbH/Barotrauma/Multiplayer` |
| **macOS** | `~/Library/Application Support/Daedalic Entertainment GmbH/Barotrauma` | `~/Library/Application Support/Daedalic Entertainment GmbH/Barotrauma/Multiplayer` |

## Shortcuts

- `Ctrl + K`: Quick Jump
- `Ctrl + S`: Export `.save` (or `CharacterData.xml`)
- `Ctrl + Z` / `Ctrl + Y`: Undo / Redo
- `Esc`: Close modals or tutorial

## Credits & License

- **Barotrauma:** Huge thanks to **FakeFish**, **Undertow Games**, and **Daedalic Entertainment** for making an amazing game and supporting open source and modding. This is an unofficial fan tool and is not affiliated with or endorsed by them.
- **Author:** Put together by **BigRedCartel**, made with the assistance of AI.
- **License & Forks:** [MIT License](./LICENSE). Bug fixes, pull requests, and modified or improved forks are welcome with attribution. Please do not re-host unmodified copies of the official site.
