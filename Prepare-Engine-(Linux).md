### Set Variables
Open a new terminal for Engine preparation. Use the block that matches your system.
```bash
# Ubuntu/Arch Linux
engine_root="/media/$USER/MMVS_EngineFiles_v2"
project_root="/media/$USER/MMVS_ProjectFiles_v2"
dev_branch="mmvs_dev" # The development branch for MMVS updates.
```
```bash
# SteamOS with an external drive
engine_root="/run/media/$USER/MMVS_Linux/MMVS_EngineFiles_v2"
project_root="/run/media/$USER/MMVS_Linux/MMVS_ProjectFiles_v2"
dev_branch="mmvs_dev" # The development branch for MMVS updates.
```

On SteamOS, run all the commands on this page directly on the host. The engine does not need the `mmvs-dev` container.

### Get Sources from GitHub
Since v0.4.8 MMVS uses a custom build of Unreal Engine.  
Use the terminal to download and check out the Unreal Engine sources. Skip this section if the repository already exists.

```bash
# Create engine root directory and navigate into it
mkdir -p "$engine_root"
cd "$engine_root"

# Initialize Git and clone the repository
git clone --depth 1 --branch "$dev_branch" git@github.com:xavier150/UnrealEngine_MMVSBuild.git "$engine_root"
git remote add upstream git@github.com:EpicGames/UnrealEngine.git

# Check that the working tree is clean
git status
```

### Reset Sources from GitHub
If the source checkout is corrupted or you need to reset it, follow these steps. This removes uncommitted changes, ignored/generated files, and all Git stashes from the Unreal Engine repository.

```bash
# Update local references with the latest changes from the server
cd "$engine_root"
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
```bash
git tag
```
-->

### Setup and Generate Project Files
Run the setup and project files generation scripts for Unreal Engine:
```bash
cd "$engine_root"
./Setup.sh
./Engine/Build/BatchFiles/Linux/SetupToolchain.sh
./GenerateProjectFiles.sh -vscode
```

### Set Engine Config
For setting IDE on Linux open `BaseEngine.ini`
```bash
code "$engine_root/Engine/Config/BaseEngine.ini"
```

And include the following:
```ini
[/Script/SourceCodeAccess.SourceCodeAccessSettings]
PreferredAccessor=VisualStudioCode
```

For speeding up Engine Compiling open `BaseEngine.ini`
```bash
code "$engine_root/Engine/Config/BaseEngine.ini"
```
Search for `WorkerProcessPriority` and change it from `-1` to `1`

### Build Engine
Build the Unreal Editor and shader worker from the engine root directory:
```bash
cd "$engine_root"

# Build Unreal Engine
./Engine/Build/BatchFiles/Linux/Build.sh UnrealEditor Linux Development
./Engine/Build/BatchFiles/Linux/Build.sh ShaderCompileWorker Linux Development
# Build UnrealLightmass (MMVS uses CPU Lightmass)
./Engine/Build/BatchFiles/Linux/Build.sh UnrealLightmass Linux Development -verbose
```
OR
* Open "UE5.code-workspace"
* Set Launch UnrealEditor (Development)
* Run Build (Ctrl+F5)

### Open Unreal Editor
Open the editor once to compile the base shaders.
```bash
cd "$engine_root"
./Engine/Binaries/Linux/UnrealEditor
```
If Unreal crashes in a Wayland session, try:
```bash
SDL_VIDEODRIVER=x11 ./Engine/Binaries/Linux/UnrealEditor
```

## Recommended Engine Configuration

Use Offset Scale for Gizmo Interaction:

- Open the Unreal Editor.
- Go to Edit -> Editor Preferences:
    - General -> Gizmos -> Gizmo Interaction -> Scale Type: Set "Offset"
    - General -> Region & Language -> Internationalization -> Editor Language: Set "English"
- Edit -> Keyboard Shortcuts:
    - Click `Import...` -> `$project_root/Tools/Keyboard Shortcuts Backup 2026-10-24 021702.ini`
- Restart

## Steps before any packaging

No idea why but Cesium requires a connected account before packaging any project that uses it. Make sure you are logged in to your Cesium account within the Unreal Editor.

Else you will get that error during packaging:
```log
LogPluginManager: Error: Plugin 'CesiumForUnreal' failed to load because module 'CesiumRuntime' could not be found.  Please ensure the plugin is properly installed, otherwise consider disabling the plugin for this project.
```

# More Information
https://github.com/EpicGames/UnrealEngine
https://youtu.be/Pt8oudvCPUA?si=CVZyrb8ixdmLFTGG
https://voithos.io/articles/building-unreal-engine-from-source-for-vscode/

Return to [Dev Notes](Dev-Notes)