* Dev Notes: [Dev Notes](https://github.com/xavier150/MMVS/wiki/Dev-Notes)
* Linux: [Prepare Engine (Linux)](https://github.com/xavier150/MMVS/wiki/Prepare-Engine-(Linux))

### Get sources from GitHub
Open console from `M:\MMVS_EngineFiles` (Skip if it already exists)
```git
git clone git@github.com:EpicGames/UnrealEngine.git
```

### Prepare Files
Open console from the `M:\MMVS_EngineFiles\UnrealEngine` folder or move to folder `cd UnrealEngine`
Update local references with the latest changes from the server:
```git
git fetch
```

Reset all local changes and switch branches:
```git
git clean -fdx
git reset --hard HEAD
git stash clear
```

Check is clean with:
```git
git status
```

List available tags and update:
- Press 'Space' to move to the bottom of the page.
- Press the 'q' button to exit interactive mode.
```git
git tag
git checkout 5.4.4-release
```

Run the setup and project files generation scripts for Unreal Engine:
```cmd
.\Setup.bat
.\GenerateProjectFiles.bat
```

### Set Engine Config

For disabling git check open `BuildConfiguration.xml`
```
notepad .\Engine\Saved\UnrealBuildTool\BuildConfiguration.xml
```

Replace its content with:
```xml
<?xml version="1.0" encoding="utf-8" ?>
<Configuration xmlns="https://www.unrealengine.com/BuildConfiguration">

<SourceFileWorkingSet> 
<Provider>None</Provider> 
<RepositoryPath></RepositoryPath> 
<GitPath></GitPath> 
</SourceFileWorkingSet>
</Configuration>
```

For speeding up Engine Compiling open `BaseEngine.ini`
```
notepad .\Engine\Config\BaseEngine.ini
```
Search for `WorkerProcessPriority` and change it from `-1` to `1`

### Build Engine
Use command
```
.\Engine\Build\BatchFiles\Build.bat UnrealEditor Win64 Development -waitmutex
```
OR
* Open "UE5.sln"
* Set Development Editor, Win64, UE5  
    <img width="559" height="32" alt="image" src="https://github.com/user-attachments/assets/98660ef2-c4b9-4e10-a264-5f9b39336776" />  
* Right Click Solution -> Build Solution


Then

- Download the latest Clang for Unreal Engine. (Cross-Compile Toolchain) Restart if first install or changes
https://dev.epicgames.com/documentation/en-us/unreal-engine/linux-development-requirements-for-unreal-engine?application_version=5.4

### Build UnrealLightmass
MMVS use CPU Lightmass.
```
./Engine/Build/BatchFiles/Build.bat UnrealLightmass Win64 Development -verbose
```

### External Engine Plugins
MMVS use some external plugins.
The following plugin need to be installed in the engine, not in the project.

**Visual Studio Integration Tool Status**
(v2.5 for Unreal Engine 5.4) <- Can be installed from Visual Studio in the "Unreal Engine Integration Configuration" page.

**Assets Cleaner - Project Cleaning Tool**
- Install it from Fab in Unreal Engine 5.4 [Fab link](https://www.fab.com/listings/907039cf-f267-489e-afe4-7e74768e9b7a)
- then copy the folder "AssetsCleaner" from Unreal Engine 5.4 to the build from source folder in `M:\MMVS_EngineFiles\UnrealEngine\Engine\Plugins\Marketplace`

**CesiumForUnreal**
- Install it from Fab in Unreal Engine 5.4 [Fab link](https://www.fab.com/listings/76c295fe-0dc6-4fd6-8319-e9833be427cd)
- then copy the folder "CesiumForUnreal_5.4" from Unreal Engine 5.4 to the build from source folder in `M:\MMVS_EngineFiles\UnrealEngine\Engine\Plugins\Marketplace`

### Open Editor
```
./Engine/Binaries/Win64/UnrealEditor.exe
```

# More Infos
https://github.com/EpicGames/UnrealEngine