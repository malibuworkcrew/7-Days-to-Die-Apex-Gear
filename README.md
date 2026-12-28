# Apex Gear

**7 Days to Die** · v1.0.0-beta.1 · V3.5.0 b16 • Steam 27246757

[**Download this release**](../../releases/tag/v1.0.0-beta.1) · [Latest downloads](../../releases) · [Change history](CHANGELOG.md) · [Report an issue](../../issues/new/choose)

**Experimental prerelease**

Craft 168 workbench recipes across tools, weapons, armor, ammunition, robotics and five vehicle upgrades.

## First steps in the game

Search for Apex at a workbench. Start with Composite Plates. Harvesting Tools 85 unlocks the Redwood Chainsaw. Convert a bicycle, minibike, motorcycle, 4x4 or gyrocopter to Switchback, Courier, Pursuit, Bastion or Peregrine. See the field guide for costs and unlocks.

Open the included guides locally after extracting the ZIP. [Apex Field Guide](assets/Apex-Field-Guide.html) · [Vehicle guide](assets/Vehicle-guide.txt)

## Before installing

- **Target build** — V3.5.0 b16 • Steam 27246757
- **Requirements** — Native XML modlets. No extra loader. Setup uses [Python 3.10 or newer](https://www.python.org/downloads/). No Python packages are needed.
- **Saves** — Try a new Creative world first. Placed blocks, equipment and vehicles depend on the mod. Make a separate manual save before changing mods.
- **Multiplayer** — Match host and client versions and settings. Dedicated servers require their active user data folder.
- **Conflicts** — Avoid other ApexGear copies, overhauls that replace progression and mods that redefine vehicle or item IDs. Automatic checks cannot detect every gameplay conflict.

## Windows

1. Close the game. Under Releases → Assets download **Apex-Gear-v1.0.0-beta.1.zip** and choose Extract All. Keep the entire extracted folder together outside the game.
2. Double-click `Install.cmd`. If Python is missing, the launcher can offer a per-user installation through Windows Package Manager.
3. Check that setup reports success. If asked to choose an installation, select the game profile at `%APPDATA%/7DaysToDie` (the folder containing `Mods`). Drag that folder onto the installer to specify it directly.

To check the download in PowerShell use `Get-FileHash ".\Apex-Gear-v1.0.0-beta.1.zip" -Algorithm SHA256`. Compare the full digest with the accompanying .sha256 file.

### Linux and macOS

Linux via Proton is experimental. Use the Windows game build and supply the game profile inside the Steam prefix. Look under `steamapps/compatdata/251570/pfx/drive_c/users/steamuser/AppData/Roaming/7DaysToDie`. For native Linux or macOS, supply the existing game profile containing Mods. Native ports have not been tested.

From the extracted folder run `sh ./Install.sh "/full/path/to/target"`. Remove with `sh ./Uninstall.sh "/full/path/to/target"` or add `--purge-config` to delete personal settings. Use Python 3.10 or later and close the game first.

## Customize

Edit `config/settings.json` before the first installation. On subsequent runs the saved copy at `~/.game-mod-settings/apex/settings.json` takes priority. The tilde means your user folder. Edit that file while the game is closed and run setup again. To apply a new configuration explicitly, run `.\Install.cmd --config ".\config\settings.json"` from PowerShell. Use JSON values and double quotes for text. Invalid values cancel setup. Switch a feature off with `false` where offered. Guides show default values.

| Setting | Default | Allowed | Effect |
|---|---|---|---|
| `platesPerBatch` | `5` | 1–50 (integer) | Composite Plates per batch. |
| `vehicleConversions` | `true` | true, false | Enable five conversion recipes. Vehicle definitions stay loaded. |
| `ammoRecipes` | `true` | true, false | Enable bulk recipes that consume stock ammunition. |
| `craftTimePercent` | `100` | 10–500 (integer) | Crafting time as a percentage, except plates. |

## Upgrade or remove

Extract a new release to a fresh folder. Close the game and run the new installer. Backups of replaced versions go in `.mod-backups` under the selected folder. Removal moves the verified mod there. Existing untracked copies and edited files block replacement. If migrating from a personal build with no receipt, move that mod outside the game first and transfer settings manually. Keep unknown files and other mods intact.

Close the game and double-click `Uninstall.cmd` or run `.\Uninstall.cmd`. To remove personal settings too, run `.\Uninstall.cmd --purge-config`. Any separate loaders, backups and saved progress stay in place. Use a pre-mod save for rollback.

## Known issues and testing

Empty vehicles before converting. Fuel, cargo and attachments do not transfer. Game model references require the stock assets.

Offline checks include source and configuration validation, ZIP verification, and installation and removal in an isolated Windows test folder. No live game or multiplayer test was performed for this repack.

**Next test** — Drive and fly all conversions, check storage and test a server restart.

## Troubleshooting

- If setup cannot find the game, run it once and close it. Select the game profile at `%APPDATA%/7DaysToDie` (the folder containing `Mods`).
- If verification fails, extract a fresh matching release. Check for duplicates, competing mods and a changed game build.
- If the feature is missing, check that the game loaded the mod and its dependencies. Use a temporary save to isolate conflicts.
- [Submit a bug report](../../issues/new/choose) with version, load order, expected behavior and steps to reproduce. Redact personal paths and account details.

## Credits and source

Created with AI assistance. Original code is MIT licensed. The code license excludes artwork, audio, game content, trademarks and third-party tools. Included original media is supplied for use with this mod. Assets referenced by game ID come from the player’s installation. [Game community](https://steamcommunity.com/app/251570/discussions/) · [License](LICENSE)

From a source checkout run `python -B -m unittest discover -s tests` and `python scripts/pack.py v1.0.0-beta.1`. The ZIP and checksum appear in `dist`. Install from the player ZIP for generated content. See [maintenance notes](MAINTAINING.md).
