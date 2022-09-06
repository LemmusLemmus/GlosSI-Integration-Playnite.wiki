If any of these limitations are problematic, feel free to [open an issue](https://github.com/LemmusLemmus/GlosSI-Integration-Playnite/issues).

## Changing the name and icon of an integrated game
Table over where it is OK to change the name and icon of a game/shortcut that has been integrated in Playnite, without having to change things elsewhere:
| Modification  | Playnite | GlosSIConfig | Steam |
| :---  | :---: | :---: | :---: |
| Name  | ⚠️ | ❌ | ❌ |
| Icon  | ⚠️ | - | ✔️ |

- If the name of the game is changed in Playnite, the overlay will no longer be able to launch. Simply removing and re-adding the integration should fix the issue.
- If the icon of the game is changed in Playnite, the overlay will no longer be able to find the icon. There are two ways to solve this: remove and re-add the integration, or update the path to the icon in Steam.

All other game properties should be modifiable without any problems.

## Miscellaneous
[![Latest GlosSI version](https://img.shields.io/github/v/release/Alia5/GlosSI?color=efa000&include_prereleases&label=Latest%20GlosSI%20version)](https://github.com/Alia5/GlosSI/releases)
- Older versions of GlosSI (v0.0.7.0 and earlier) do not support Unicode characters in game names and/or icon paths. Please use an up-to-date version of GlosSI for the latest fixes and improvements.
- Game names that are identical (when illegal file name characters have been removed) will overwrite and use the same `.json` configuration file. This should generally not be a problem.
- Steam shortcuts will be added to Steam, as such they will be present in your Steam library. These Steam shortcuts only open the overlay associated with the game and not the game itself. If they are clogging up your Steam library, do not remove them, as it will break the integration. Instead, simply hide the games in Steam via right-click → Manage → Hide.
- For "Add Integration" to automatically avoid Steam games, the source of the Steam games should be set to "Steam" (case insensitive).