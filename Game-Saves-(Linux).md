Macro Micro VR Service saves data such as graphics settings or character customization to your computer,  
so that it can reuse it when you restart the game and avoid resetting your preferences.  
On Linux, the game files and saves are stored in the `.config` folder.  
For other Platforms -> [Game Files and Saves](Game-Saves)

## Access the Saved folder
- Open your file manager and go to the path `~/.config/Epic/MacroMicroVrService/Saved/`  
- The full path will look like this: `/home/[YourUserName]/.config/Epic/MacroMicroVrService/Saved/`  
- Alternatively, open a terminal and type `xdg-open ~/.config/Epic/MacroMicroVrService/Saved/`  

Note: the `.config` folder is hidden by default. Press `Ctrl + H` in most file managers to show hidden files.

![Save Location Screenshot](images/save_game/linux/linux_save_location_screenshot.webp)

## Folder info
- Settings, Preferences, Character Customization, and User Options are stored in `Saved/SaveGames`
- In-game screenshots are stored in `Saved/Screenshots/Linux`
- Log files are stored in `Saved/Logs` (when the game crashes)
- Crash info files are stored in `Saved/Crashes` (when the game crashes)
- Hard config files are stored in `Saved/Config/Linux`

## Info
v0.4.1.1 and older versions no longer support the new save structure used in v0.4.2 and newer versions.  
A save edited in v0.4.2 and newer versions will crash the game in v0.4.1.1 and older versions.  
You will have to reset or remove all game save files.

In general, it's not recommended to go back to an older version of the game once you've updated to a newer version.  
If you want to save your skin customization outside the game save system, you can extract it in the Character Customization menu.

## Actions
### Remove All Saved Files
If you want to remove all saved files:
- Close the game if it is running.
- Open your file manager and go to the path `~/.config/Epic/MacroMicroVrService/`  
- Locate the folder named `Saved`. This folder contains all your game save files.
- Remove the folder named `Saved` to delete all your game save files.  
    (You can also rename the folder to `Saved_old` if you want to keep a backup of your old saves.)

### Reset Debug Saves
If you want to reset the debug settings:
- Close the game if it is running.
- Open your file manager and go to the path `~/.config/Epic/MacroMicroVrService/Saved/SaveGames/`  
- Then remove the file `DebugV2.sav`.

Return to [Game Files and Saves](Game-Saves)
