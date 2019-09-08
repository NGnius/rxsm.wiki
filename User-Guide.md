# ![RXSM logo](https://raw.githubusercontent.com/NGnius/rxsm/develop/resources/images/icon-64.png) RXSM User Guide
# Table of Contents

**[Getting Started](#getting-started)**

**[Updating](#updating)**

**[Installation](#installation)**

**[Configuration](#configuration)**

**[Usage](#usage)**

# Getting Started

NOTE: This primarily deals with running on Windows, but the general information also applies to Linux and MacOS (with minor tweaks to filenames).

If you have questions after reading this guide, please ask them on the [ExMods Discord server](https://discord.gg/xjnFxQV).

# Updating

### Most Versions

Steps:
1. Download the new version's zip file and extract it to a new folder
2. Copy the config.json file from your old version's folder to the new folder

That's it. You should now be able to use the updated version of rxsm.

### v0.0.2 or v0.0.2a to v0.0.3

Along with the instructions for [most versions](https://github.com/NGnius/rxsm/wiki/User-Guide/#most-versions):

Edit config.json and swap "play-path" and "build-path" (if they are swapped by default)

# Installation

I know everyone is expecting a fancy installer, but it's unnecessary.
To install rxsm, simply download and extract the zip file from the latest [release](https://github.com/NGnius/rxsm/releases). Be sure to get the one with "win" or "windows" in the name, as that's the version for Windows. You can now run rxsm by double-clicking `rxsm.exe` in the folder you extracted the zip file to. 

NOTE: if no saves are shown when the window opens, even after toggling the mode, please complete all the configuration instructions (right below this message)

# Configuration

Starting with v0.0.4, a prompt will appear if RXSM cannot find where you installed RobocraftX.
You can find the RCX install location in Steam: `Right click RobocraftX's name in the Library menu > select Properties > go to the Local Files tab > Browse Local Files`

### Advanced Configuration

Once `rxsm.exe` has been run once, a file called config.json will appear in rxsm's folder. This can be used to customize rxsm. To start customizing, close the rxsm window and open config.json with your favourite text editor. It should look something like this:
```Javascript
{
  "play-path": "C:\\path\\to\\play\\saves",
  "build-path": "C:\\path\\to\\build\\saves",
  "creator": "unknown",
  "force-creator?": false,
  "log": "log.txt",
  "copyable-save": "default_save",
  "icon": "icon.svg",
  "force-unique-ids?": false,
  "settings-icon": "settings.svg",
  "snapshot-period": 0,
  "version": "v1.0.0"
}
```
If you are having issues with saves not displaying, you only need to worry about the values to the right of `play-path` and `build-path`. **This DOES NOT mean you can delete the other stuff**

### play-path
The location of your community/play mode game saves. The path value you should use is

```[RobocraftX Install location]\\RobocraftX\\RobocraftX_Data\\StreamingAssets\\Games\\Freejam```

where **[RobocraftX Install location]** is the actual location where Steam installed RobocraftX. You can find this in your Steam Library tab: `Right click RobocraftX's name in the menu > select Properties > go to the Local Files tab > Browse Local Files`. Replace `C:\\path\\to\\play\\saves` (or whatever your value is) with the path you just made. Note the double backslashes; those are necessary. A single backslash will work in File Explorer but not in config.json, so please double-up any backslashes when putting the value into config.json values.

### build-path
The location of your creative/build mode game saves. The path you should use is

```C:\\Users\\[USER]\\AppData\\LocalLow\\Freejam\\RobocraftX\\Games```

where **[USER]** is your Windows username. Please verify it is correct by pasting the path into the address bar near the top of File Explorer (aka My Computer, My PC, My Documents, etc.).  Replace `C:\\path\\to\\build\\saves` (or whatever your value is) with the path you just made. Note the double backslashes; those are necessary. A single backslash will work in File Explorer but not in config.json, so please double-up any backslashes when putting the value into config.json values. If you're using an OS that doesn't use the escape character as a file separator, you can skip the slash double-up.

### creator
Your preferred online name (surrounded by quotation marks). 

This is the value that will be used for every save's `CreatorName` value when `force-creator?` is set to `true`. This has no effect when `force-creator?` is `false`.

### force-creator?
Whether to force the `creator` value for all GameData.json files. The value can be `true` or `false` (without quotation marks).

See [creator](https://github.com/NGnius/rxsm/wiki/User-Guide#creator) for more information.

### log
The location to save the log file.

The file does not have to exist, but the folders specified in the path must exist. The location must be a file, not a folder.

### copyable-save
The path value of the location to the default save folder. This folder will be copied whenever the *New* button is clicked.

The folder should be a valid RobocraftX save; it must contain all three files included in a save. See the `default_save` folder provided with all RXSM releases for an example.

### icon
The icon displayed in the taskbar and upper-left corner of the RXSM window. 

Two icons are included in the RXSM folder. By default, `icon.svg` is used, but `icon-min.svg` can be specified as icon instead. Other files in SVG or JPG formats can be used too.

### force-unique-ids?
Whether to enforce unique IDs in GameData.json files. The value can be `true` or `false` (without quotation marks).

It is recommended to be set to `true`, but is set to `false` by default to prevent modifications to GameData.json files.

### settings-icon
The icon displayed to the right of the save mode tab, for opening the settings menu.

By default, this is set to use the `settings.svg` icon. Any file in SVG or JPG format can be used instead.

### snapshot-period
The time, in nanoseconds, between snapshots of the active save. RXSM must be open for these to occur.

Set the time to 0 to disable it. If no changes have occurred during a during a time period, a snapshot will not be created.

### version
RXSM's version. This is used to keep track necessary upgrade code, so you probably shouldn't modify this.

# Usage

If you have completed the Installation and Configuration steps correctly, a window should open when you double-click rxsm.exe.

## Main Window
![Main Window](https://raw.githubusercontent.com/NGnius/rxsm/develop/resources/images/main.png)

Click a tab in the tab menu to switch between displaying "Community Games" ("Play") and "Creative Mode" ("Build") saves.

Click the gear icon to open the settings menu.

Use the dropdown menu just below the tab menu to select a save.

Click *New* beside the dropdown menu to create a new save.

Click the save's thumbnail to change it and *Save* to save the change. Your photo must be in the [JPEG](https://en.wikipedia.org/wiki/JPEG) format (and end with `.jpg`).

Click *Save* to save changes to the input fields & thumbnail, and *Cancel* to revert unsaved changes.

Click *Activate* to change the current save into the active state so that RCX load its when you click on Build Game. (Build mode only)

Click *Toggle Location* to move the selected save to the opposite game-mode (Build->Play or Play->Build).

Click *Versions* to open the versions menu.
