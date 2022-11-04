# Games files and saves
Macro Micro VR services save data such as graphics settings or character customization to your computer, so that it can reuse it when you restart the game.  
You can found the location of saved file here:  
`C:\Users\[YourUserName]\AppData\Local\MacroMicroVrService`  
Or press Windows + R and type `%LOCALAPPDATA%\MacroMicroVrService\` for open the folder.

![image](https://user-images.githubusercontent.com/7216958/193411221-1252745f-77c3-4c34-b1c1-4dcd5ef981f3.png)


### Folder infos (Windows)
- Settings Preferences, Character Customization and User Options are stored in `Saved/SaveGames`
- In game screenshots are stored in `Saved\Screenshots\Windows`
- Log files are stored in `Saved\Logs` (When the game crash)
- Crashes info files are stored in `Saved\Crashes` (When the game crash)
- Hard configs files are stored in `Saved\Config\Windows`

### Folder infos (Linux)
- Settings Preferences, Character Customization and User Options are stored in `Saved/SaveGames`
- In game screenshots are stored in `Saved\Screenshots\Linux`
- Log files are stored in `Saved\Logs` (When the game crash)
- Crashes info files are stored in `Saved\Crashes` (When the game crash)
- Hard configs files are stored in `Saved\Config\Linux`

### Actions
- If you want reset the full game saved files rename the folder `Saved` to `Saved_old`
- If you want remove the full game saved files remove the folder `Saved`

### Info
V0.4.1.1 and older version no longer support the new save structure used in v0.4.2 and new version.
So a save edited in v0.4.2 and new version will crash the game in v0.4.1.1 and older version.
You will have to reset or remove the full game saved files.