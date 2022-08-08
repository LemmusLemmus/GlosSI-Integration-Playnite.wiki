## Changing the name and icon of an integrated game
Table over where it is OK to change the name and icon of a game/shortcut that has been integrated in Playnite, without having to change things elsewhere:
| Modification  | Playnite | GlosSIConfig | Steam |
| :---  | :---: | :---: | :---: |
| Name  | ⚠️ | ❌ | ❌ |
| Icon  | ⚠️ | ✔️ | ✔️ |

- If the name of the game is changed in Playnite, the overlay will no longer be able to launch. Simply removing and re-adding the integration should fix the issue.
- If the name of the game is changed in GlosSIConfig or Steam, the overlay will no longer be able to launch. To fix this, either change the name of the game in Playnite to match that which was set using GlosSIConfig or Steam, or remove and re-add the integration.
- If the icon of the game is changed in Playnite, the overlay might no longer be able to find the icon. There are two ways to solve this: remove and re-add the integration, or update the path to the icon in Steam.

All other game properties should be modifiable without any problems.

## Miscellaneous
- Game names and icon paths containing Unicode characters are not supported by the latest (as of writing this) GlosSI version (0.0.7.0). The next GlosSI release should fix this. If you are feeling experimental, the latest GlosSI snapshot builds can be found [here](https://ci.appveyor.com/project/Alia5/glossi/history).
- Game names that are identical (when illegal file name characters have been removed) will overwrite and use the same `.json` configuration file. This should generally not be a problem.
- Steam shortcuts will be added to Steam, as such they will be present in your Steam library. If they are clogging up your Steam library, do not remove them, as it will break the integration. Instead, simply hide the games in Steam via right-click → Manage → Hide.
- For "Add Integration" to automatically avoid Steam games, the source of the Steam games should be set to "Steam" (case insensitive).