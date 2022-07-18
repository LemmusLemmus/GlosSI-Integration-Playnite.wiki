## Changing the name and icon of an integrated game
Table over where it is OK to change the name and icon of a game/shortcut:
| Modification  | Playnite | GlosSIConfig | Steam |
| :---  | :---: | :---: | :---: |
| Name  | ⚠️ | ❌ | ❌ |
| Icon  | ⚠️ | ✔️ | ✔️ |

- If the name of a game in Playnite that has been integrated is changed, the overlay will no longer be able to launch. Simply removing and re-adding the integration should fix this issue.
- If the icon of a game in Playnite that has been integrated is changed, the overlay might no longer be able to find the icon. There are two ways to solve this: remove and re-add the integration, or update the path to the icon in Steam.

All other game properties should be modifiable in Playnite without any problems.

## Miscellaneous
- Steam shortcuts will be added to Steam, as such they will be present in your Steam library. If they are clogging up your library, do not remove them, as it will break the integration. Instead, simply hide the games in Steam via right-click → Manage → Hide.
- Game names containing UTF-16 characters are currently not supported. This will hopefully be fixed soon.
- Game names that are identical (when illegal file name characters have been removed) will overwrite and use the same `.json` configuration file. This should generally not be a problem.