# Getting Started

NOTE: This primarily deals with running on Windows, but the general information also applies to Linux and MacOS (with minor tweaks to filenames)

## Updating

### v0.0.3 to v0.0.4

Steps:
1. Download the v0.0.4 release zip file and extract it to a new folder
2. Copy the config.json file from your v0.0.3 folder to the new v0.0.4 folder

### v0.0.2 or v0.0.2a to v0.0.3

Steps:
1. Download the v0.0.3 release zip file and extract it to a new folder
2. Copy the config.json file from your v0.0.2 folder to the new v0.0.3 folder
3. Edit config.json and swap "play-path" and "build-path" (if they are swapped by default)

That's it. You should now be able to use the updated version of rxsm.

### v0.0.1-gui to v0.0.2

Steps:
1. Download the v0.0.2 release zip file and extract it to a new folder
2. Copy the config.json file from your v0.0.1 folder to the new v0.0.2 folder

That's it. You should now be able to use the updated version of rxsm.

## Installation

I know everyone is expecting a fancy installer, but it's unnecessary.
To install rxsm, simply download and extract the zip file from the latest [release](https://github.com/NGnius/rxsm/releases). Be sure to get the one with "win" or "windows" in the name, as that's the version for Windows. It doesn't matter where you extract the zip file to. You can now run rxsm by double-clicking `rxsm.exe` in the folder you extracted the zip file to. 

NOTE: if no window opens, or no saves are shown when the window opens, please complete all the configuration instructions (right below this message)

## Configuration

Starting with v0.0.4, a prompt will appear if RXSM cannot find where you installed RobocraftX.
You can find this location in Steam: `Right click RobocraftX's name in the Library menu > select Properties > go to the Local Files tab > Browse Local Files`

### Advanced Configuration

Once `rxsm.exe` has been run once, a file called config.json will appear in rxsm's folder. This can be used to customize certain aspects of rxsm. To start customizing, close the rxsm window (if it's open) and open config.json with your favourite text editor. It should look something like this:
```Javascript
{
  "play-path": "C:\\path\\to\\play\\saves",
  "build-path": "C:\\path\\to\\build\\saves",
  "creator": "unknown",
  "force-creator?": false,
  "log": "log.txt",
  "copyable-save": "default_save"
}
```
You only need to worry about the values to the right of `play-path` and `build-path`. **This DOES NOT mean you can delete 
the other stuff**

We'll start with `build-path`.

### build-path
For `build-path`, the path value you should use is

```C:\\Users\\[USER]\\AppData\\LocalLow\\Freejam\\RobocraftX\\Games```

where **[USER]** is your Windows username. Please verify it is correct by pasting the path into the address bar near the top of File Explorer (aka My Computer, My PC, My Documents, etc.).  Replace `C:\\path\\to\\build\\saves` (or whatever your value is) with the path you just made. Note the double backslashes; those are necessary. A single backslash will work in File Explorer but not in config.json, so please double-up any backslashes when putting the value into config.json values.

### play-path
For `play-path`, the path value you should use is

```[RobocraftX Install location]\\RobocraftX\\RobocraftX_Data\\StreamingAssets\\Games\\Freejam```

where **[RobocraftX Install location]** is the actual location where Steam installed RobocraftX. You can find this in your Steam Library tab: `Right click RobocraftX's name in the menu > select Properties > go to the Local Files tab > Browse Local Files`. Replace `C:\\path\\to\\play\\saves` (or whatever your value is) with the path you just made. Note the double backslashes; those are necessary. A single backslash will work in File Explorer but not in config.json, so please double-up any backslashes when putting the value into config.json values.

## Usage

If you have completed the Installation and Configuration steps correctly, a window should open when you double-click rxsm.exe.

Click the *Toggle Mode* button to switch from displaying "Community Games" (formerly "Play Games") to "Creative Mode" (formerly "Build Game") saves (or vice versa). The current mode is displayed just to the right of the button.

Use the dropdown menu just below that to select a save.

Click the save's thumbnail to change it and *Save* to save the change. Your photo must be in the [jpeg](https://en.wikipedia.org/wiki/JPEG) format.

Click the *Activate* button or checkbox to swap the current save into the active state so that RCX load its when you click on Build Game. (Build mode only) **DO NOT do this while building a game, you may corrupt and/or delete both saves**

Click the *Save* button to save changes to the input fields & thumbnail, and *Cancel* to revert unsaved changes.

Click the *Toggle Location* button to move the selected save to the opposite game-mode (Build->Play or Play->Build).
