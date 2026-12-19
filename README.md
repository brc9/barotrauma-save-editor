# EUROPA TERMINAL: Barotrauma Save Editor

> **Created by BigRedCartel**  
> A 100% client-side, single-file save editor for **Barotrauma** (`1.x` – `1.15+`, including the free Companion Update and **Home & Harbor DLC** support).
> Note: This was created primarily with the help of **AI**. I understand the criticism I may face with this, but I just wanted a save editor to use for my friends and I. If you have any questions, comments, concerns, suggestions, or bugs, please contact me on discord (bigredcartel), and I'll try and answer ASAP. Thank you!

Your save files **never leave your computer**. Everything—including `.save` GZip unpacking/repacking, `.sub` decompression, XML editing, and Multiplayer `CharacterData.xml` handling—runs directly in your browser with zero external servers, tracking, or dependencies.

---

> [!WARNING]
> **Back Up Your Saves First!** Always make a backup copy of your `.save` and `*_CharacterData.xml` files before editing or overwriting them. While Europa Terminal validates XML syntax and enforces Barotrauma's native engine limits (such as `MaxMoney`, `deliverimmediately="false"`, and `SaveUtil.cs` entry headers), keeping a backup ensures you can always roll back.

---

## Features

### Submarine Terminal UI & Themes
- **6 Barotrauma-Lore Terminal Palettes** via the bottom-right **Themes** dock:
  - **Europa Sonar** *(Default cyan nav-terminal)*
  - **Coalition Steel** *(Europa Coalition naval blue)*
  - **Separatist Rust** *(Jovian Separatist industrial orange)*
  - **Calyx Husk** *(Velonaceps Calyx bioluminescent violet)*
  - **Honkmother** *(Children of the Honkmother gold & magenta)*
  - **Hydrothermal CRT** *(Warm amber phosphor monitor)*
- **Toggleable CRT Scanlines & Sonar Grid** overlay, custom monochrome SVG icons, and an **optional 10-step Interactive Spotlight Tutorial** with a built-in v1.15 demo campaign so you can test every feature risk-free.

### Campaign, Economy & Save Diagnostics
- **Native `.save` & `.sub` Archive Engine:** Drag and drop `.save` archives, unpacked `gamesession.xml`, standalone `.sub` files, and Multiplayer `*_CharacterData.xml` (even simultaneously). Repacks cleanly into Barotrauma's native `SaveUtil.cs` GZip binary format.
- **Ship Bank (`<Wallet>`):** Edits the real `<Wallet balance="..." rewarddistribution="..."/>` tag (clamped safely to Barotrauma's `MaxMoney = 1,073,741,823`) instead of stale legacy attributes.
- **Official Difficulty Presets & Rules:** One-click `Easy`, `Normal`, `Hard`, `Abyssal`, and `Chill / Low Grind` presets, Jovian Radiation control, Owned Submarines, Team Unlocked Recipes, Submarine Pets, and **Singleplayer ↔ Multiplayer Save Conversion** (plus importing MP players into SP crew).
- **Automatic Save Integrity Diagnostics:** Flags stuck cargo delivery flags, `cheatsenabled` achievement locks, out-of-bounds bank balances, missing owned subs, hostile factions, permadeath flags, injured crew, and Home & Harbor DLC dependencies—with 1-click fixes.

### Authentic 12-Category Shipyard & Crush Depth
- Full 12-category Shipyard synced with Barotrauma's `UpgradeManager`, Tier 1/2/3 & Class (`Scout` / `Attack` / `Transport`) caps, and a live **Estimated Crush Depth Meter** (`~3,500 m` base + `20%` per Reinforced Hull level) with biome depth readiness.
- Automatic metadata syncing for Mechanic **`Retrofit`** (`tiermodifiers.increasewallhealth`) and **`Iron Storm`** (`tiermodifieroverride = 3`) so elevated upgrades persist when loading into Barotrauma.
- Optional setting to unlock vanilla tier caps or edit modded upgrade keys.

### Interactive Europa Map, Stores & Cargo
- **Europa Map:** Pan & zoom across all 6 biomes (`Cold Caverns` → `Eye of Europa`), teleport your submarine, set waypoints, rename outposts properly (sets `rawName`), edit colony `BasePopulation` & `TimesVisited`, reveal the full map (`<discovered>`), unlock biome gates, activate beacon stations, toggle outpost missions, and respawn killed NPCs.
- **Outpost Stores:** Edits direct `<store>` children safely without touching `<lifetimestock>`, includes a 1-click **Reset Lifetime Stock** button, live stock search, and merchant bank/restock controls.
- **Cargo Manifest:** Queue custom items or 5 one-click supply packs (Armory, Fuel & O2, Medbay, Deep Diving Suits, Crafting Alloys) with `deliverimmediately="false"` enforced so Barotrauma reliably spawns deliveries on undock.

### Personnel, Limbs & 115+ Verified Afflictions
- **Multiplayer Players (`CharacterData.xml`) & Crew/AI Bots:** Edit wallets, reward split, exact `CharacterInfo.cs` XP/level math (`450 + 500·L` per level + `+1 Lv` button), skills (with optional >100 uncapped mode), talents, standing AI orders, Reserve Bench, and permadeath flags.
- **Copy & Import Player XML:** Copy a player's `<CharacterCampaignData>` block and paste/import it into another Multiplayer campaign to migrate characters cleanly.
- **Verified Affliction Registry & Smart Heal:** Every affliction is classified into **BUFF** *(green, kept)*, **DEBUFF** *(amber, cleared)*, **INJURY** *(red, cleared)*, or **CUSTOM** *(violet, kept)*.
  - **Smart Heal** clears limb injuries (`LimbHealth`), `severedjoints`, `bleeding`, `huskinfection`, `reaperstax`, `lowmorale`, `amputationtrauma`, and addictions while **preserving** positive buffs such as `highmorale`, `excellentmorale`, `husksymbiosis`, genetic traits, talent auras, and unrecognized modded/DLC buffs.
- **Nested Container Inventory:** Expand Toolbelts, Backpacks, Diving Suits, and Weapons to inspect, repair, masterwork (`Q3`), or place items directly inside them.

### Home & Harbor DLC Support (`[H&H DLC]`)
Content that **strictly requires the Home & Harbor DLC** is explicitly marked with an **`[H&H DLC]`** badge and disclaimer throughout the editor so base-game-only players never accidentally break a save:
- **The Descendants** faction (`reputation.faction.descendants`) and outpost faction assignments
- **Descendants Merchant** (`merchantdescendants`)
- **4 Descendants Submarines:** `DTV Logistical Supremacy`, `DAV Knuckleduster`, `DSV Moral Compass`, `DAV Disproportionate Escalation`
- **DLC / Plugin Extension XML Inspector:** Automatically surfaces non-standard campaign & outpost extension nodes (`PluginCampaignSaveDelegate` / `PluginLocationSaveDelegate`) in Campaign and Europa Map tabs.
- Free **v1.15 Companion Update** content (`Mule`, `Wallaby`, prosthetics/bone saw amputation, EMP & Overcharged pulse laser ammo, farming updates) works in the base game and is supported without DLC restrictions.

---

## Where to Find Your Barotrauma Save Files

| Platform | Singleplayer | Multiplayer |
| --- | --- | --- |
| **Windows** | `%LocalAppData%\Daedalic Entertainment GmbH\Barotrauma` | `%LocalAppData%\Daedalic Entertainment GmbH\Barotrauma\Multiplayer` |
| **Linux** | `~/.local/share/Daedalic Entertainment GmbH/Barotrauma` | `~/.local/share/Daedalic Entertainment GmbH/Barotrauma/Multiplayer` |
| **macOS** | `~/Library/Application Support/Daedalic Entertainment GmbH/Barotrauma` | `~/Library/Application Support/Daedalic Entertainment GmbH/Barotrauma/Multiplayer` |

> **Multiplayer Tip:** Barotrauma saves two files side-by-side: `YourCampaign.save` and `YourCampaign_CharacterData.xml`. Drag and drop **both files at once** onto Europa Terminal, make your edits, and export both files back into your Multiplayer folder.

---

## Usage (Online vs. Offline)

### Option 1: Use the Official Hosted Web App
Open the official hosted site in any modern browser (Chrome, Edge, Firefox, Brave, Safari 16.4+ — requires native `CompressionStream` / `DecompressionStream`). While the website itself requires an internet connection to load, **all save file editing runs 100% locally in your browser**—nothing is ever uploaded.

### Option 2: Download for True Offline Use
> **Important:** **Only the downloaded local copy can be opened and used without an internet connection.** The live web version cannot be loaded offline.

1. Open the app, click the **Settings** gear icon (top-right), and click **Download Offline Bundle (.zip)** — this saves `europa-terminal.html`, `README.md`, and `LICENSE` directly to your computer. *(You can also download the files from this repository's Releases page.)*
2. Unzip the folder and double-click `europa-terminal.html` to run Europa Terminal completely offline anytime.

---

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl + K` | Quick Jump (tabs, Shipyard upgrades, outposts, stores, players, crew, themes) |
| `Ctrl + S` | Export repacked `.save` (or `CharacterData.xml` if only players are loaded) |
| `Ctrl + Z` | Undo (up to 35 steps) |
| `Ctrl + Y` / `Ctrl + Shift + Z` | Redo |
| `Esc` | Close active modal, Theme panel, or Interactive Tutorial |
| `←` / `→` | Navigate steps while the Interactive Tutorial is open |

---

## Contributing, Forks & Credits

- **Author:** **BigRedCartel**
- **License:** [MIT License](./LICENSE)
- **Forks & Modifications:** Bug reports, pull requests, and modified or improved forks are welcome (with attribution per the MIT License). Please **do not re-host unmodified copies/mirrors** of the official site—link people to the official hosted version or have them download an offline copy for personal use instead.
- **Disclaimer:** Europa Terminal is an unofficial community-made save editor and is not affiliated with, endorsed by, or sponsored by FakeFish, Undertow Games, or Daedalic Entertainment. *Barotrauma* and *Home & Harbor* are trademarks of their respective owners.
