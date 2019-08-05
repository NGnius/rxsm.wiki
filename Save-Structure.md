(Part of RCX's undocumented save structure)

Every game save is stored in a common directory (one folder for "Build Game" saves and another for "Play Games" saves). Every game save is a folder containing three files:
* [GameData.json](https://github.com/NGnius/rxsm/wiki/GameData.json), containing the save's metadata information.
* [GameSave.RCX](https://github.com/NGnius/rxsm/wiki/GameSave.RCX), containing the save's block data.
* [Thumbnail.jpg](https://github.com/NGnius/rxsm/wiki/Thumbnail.jpg), containing the save's thumbnail to display in menus.