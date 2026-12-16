### Set Variables
Open a new PowerShell window for Engine preparation.
```powershell
$engine_root = "M:\MMVS_EngineFiles_v2"
$project_root = "M:\MMVS_ProjectFiles_v2"
$dev_branch = "mmvs_dev" # The development branch for MMVS updates.
```

### Get Sources from GitHub
Since v0.4.8 MMVS uses a custom build of Unreal Engine.  
Use PowerShell to download and clone the custom Unreal Engine sources. Skip this section if the repository already exists.

```powershell
# Create engine root directory and navigate into it
mkdir -p $engine_root
cd $engine_root

# Initialize Git and clone the repository
git clone --depth 1 --branch $dev_branch git@github.com:xavier150/UnrealEngine_MMVSBuild.git "$engine_root"
git remote add upstream git@github.com:EpicGames/UnrealEngine.git

# Check that the working tree is clean
git status
```

### Reset Sources from GitHub
If the source checkout is corrupted or you need to reset it, follow these steps. This removes uncommitted changes and ignored/generated files from the Unreal Engine repository.

```powershell
# Update local references with the latest changes from the server
cd $engine_root
git fetch origin $dev_branch --depth 1
git checkout -b $dev_branch FETCH_HEAD

# Reset all local changes and switch branches
git clean -fdx
git reset --hard HEAD
git stash clear

# Check that the working tree is clean
git status
```
<!--
List available tags and update:
- Press 'Space' to move to the bottom of the page.
- Press the 'q' button to exit interactive mode.
```powershell
git tag
```
-->

### Setup and Generate Project Files
Run the setup and project files generation scripts for Unreal Engine:
```powershell
cd "$engine_root"
.\Setup.bat
.\GenerateProjectFiles.bat
```

### Set Engine Config
To speed up engine compilation, open `BaseEngine.ini`:
```powershell
notepad "$engine_root\Engine\Config\BaseEngine.ini"
```
Search for `WorkerProcessPriority` and change it from `-1` to `1`

### Build Engine
Run these commands:
```powershell
cd $engine_root

# Build Unreal Engine
.\Engine\Build\BatchFiles\Build.bat UnrealEditor Win64 Development -waitmutex
.\Engine\Build\BatchFiles\Build.bat ShaderCompileWorker Win64 Development -waitmutex
# Build UnrealLightmass (MMVS uses CPU Lightmass)
.\Engine\Build\BatchFiles\Build.bat UnrealLightmass Win64 Development -verbose
```

You can also build the engine from Visual Studio by following these steps:
* Open "UE5.sln"
* Set Development Editor, Win64, UE5  
    <img width="559" height="32" alt="Build Output Info" src="images/dev_notes/prepare_engine_windows/build_output_info.webp" />
1. Right Click on Solution -> Build Solution
2. Go in Solution/Programs/UnrealLightmass, Right Click -> Build

### Open Unreal Editor
Open the editor once to compile the base shaders.
```powershell
cd $engine_root
.\Engine\Binaries\Win64\UnrealEditor.exe -log
```

## Recommended Engine Configuration

Use Offset Scale for Gizmo Interaction:

- Open the Unreal Editor.
- Go to Edit -> Editor Preferences:
    - General -> Gizmos -> Gizmo Interaction -> Scale Type: Set "Offset"
    - General -> Region & Language -> Internationalization -> Editor Language: Set "English"
- Edit -> Keyboard Shortcuts:
    - Click `Import...` -> `$project_root\Tools\Keyboard Shortcuts Backup 2026-10-24 021702.ini`
- Restart

## Steps before any packaging

No idea why but Cesium requires a connected account before packaging any project that uses it. Make sure you are logged in to your Cesium account within the Unreal Editor.

Else you will get that error during packaging:
```log
LogPluginManager: Error: Plugin 'CesiumForUnreal' failed to load because module 'CesiumRuntime' could not be found.  Please ensure the plugin is properly installed, otherwise consider disabling the plugin for this project.
```

# More Information
https://github.com/EpicGames/UnrealEngine

Return to [Dev Notes](Dev-Notes)