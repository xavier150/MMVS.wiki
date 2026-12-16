Macro Micro VR Service saves data such as graphics settings or character customization to your computer,  
so that it can reuse it when you restart the game and avoid resetting your preferences.  
On Windows, the game files and saves are stored in the AppData local folder.  
For other Platforms -> [Game Files and Saves](Game-Saves)

## Access the Saved folder
- Press `Windows + R`, type `%LOCALAPPDATA%\MacroMicroVrService\Saved` and press Enter. This will open the folder.  
- The full path will look like this: `C:\Users\[YourUserName]\AppData\Local\MacroMicroVrService\Saved`  

![Save Location Screenshot](images/save_game/windows/windows_save_location_screenshot.webp)

## Folder info
- Settings, Preferences, Character Customization, and User Options are stored in `Saved/SaveGames`
- In-game screenshots are stored in `Saved/Screenshots/Windows`
- Log files are stored in `Saved/Logs` (when the game crashes)
- Crash info files are stored in `Saved/Crashes` (when the game crashes)
- Hard config files are stored in `Saved/Config/Windows`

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
- Press `Windows + R`, type `%LOCALAPPDATA%\MacroMicroVrService` and press Enter. This will open the folder.  
- Locate the folder named `Saved`. This folder contains all your game save files.
- Remove the folder named `Saved` to delete all your game save files.  
    (You can also rename the folder to `Saved_old` if you want to keep a backup of your old saves.)

### Reset Debug Saves
If you want to reset the debug settings:
- Close the game if it is running.
- Press `Windows + R`, type `%LOCALAPPDATA%\MacroMicroVrService\Saved\SaveGames` and press Enter. This will open the folder.  
- Then remove the file `DebugV2.sav`.

Return to [Game Files and Saves](Game-Saves)
