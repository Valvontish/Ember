# Ember

A price-check overlay for **Path of Exile 2**. Hover an item, press Ctrl+C, and see what it's worth and why.

- **Instant prices** for currency, runes, essences, omens, soul cores, uncut gems and more.
- **Uniques, rares and gems** priced from the official trade site, without tripping its rate limits.
- **Why this price**: a breakdown of what's pushing the price up or down.
- **What makes it valuable**: every mod scored by tier, roll and demand, plus a Deep check that measures what each mod is worth.
- **Stash value**: a running list total of everything you've checked.
- **Status badge** in the bottom-right corner showing the version, online status and what Ember is fetching.
- **Auto-update**: Ember checks for new versions when it opens and updates in one click.
- **Settings**: settings that save, obviously, and are available from a button in tray or the settings icon on the **Stash badge**.


## Install
1. Download **`Ember-Setup-x.y.z.exe`** from the [latest release](https://github.com/Valvontish/Ember/releases/latest).
2. Run it. Ember installs and opens on its own.

Windows may show **"Windows protected your PC"** the first time, because Ember isn't code-signed. Click **More info → Run anyway**. Updates after that install without the warning.

Set Path of Exile 2 to **Windowed Fullscreen** so Ember can show over the game.

## Use
| Key | Does |
|---|---|
| Ctrl+C on an item | Price check (popup next to the cursor) |
| Alt+D | Show the last check again |
| Alt+S | Stash value window |
| Esc | Close the popup |

## Safe by design
Ember runs in its own window on top of the game. It only reads the item text the game copies when *you* press Ctrl+C. It never reads game memory, never touches game files, never sends input to the game, and never asks for your login.

---
Ember is not affiliated with or endorsed by Grinding Gear Games.
