### Set Variables
Open a new terminal for Project preparation.
```bash
# Ubuntu/Arch Linux
engine_root="/media/$USER/MMVS_EngineFiles"
project_root="/media/$USER/MMVS_ProjectFiles_v2"

# SteamOS with an external drive: use these paths instead
# engine_root="/run/media/$USER/MMVS_Linux/MMVS_EngineFiles"
# project_root="/run/media/$USER/MMVS_Linux/MMVS_ProjectFiles_v2"
```

### Install SVN Client
Before checking out the project, follow the distro-specific SVN setup in [Prepare System (Linux)](Prepare-System-(Linux)).

### Get Project Sources from SVN
For Ubuntu/Debian and Arch Linux, check out both repositories from a terminal with `svn` installed. Skip this step if the project directory already exists.

The modding files are not included in the main SVN repository because they are not part of the main project and cannot be shared publicly.

```bash
mkdir -p "$project_root"
cd "$project_root"
svn checkout svn://nastycore/MacroMicroVrService_v2/branches/dev "$project_root"
```

The modding files are not included in the main SVN repository because they are not part of the main project and cannot be shared publicly.

Still in the console after checking out the main project:
```bash
svn checkout svn://nastycore/MMVS_Additional/branches/dev/engine/Plugins/MMVS_Add "$project_root/UnrealProject/Plugins/GameFeatures/MMVS_Add"
```

For SteamOS, enter the SVN container from the host terminal:
```bash
distrobox enter mmvs-dev
```
Then, inside the container, set the project path and check out both repositories:
```bash
project_root="/run/media/$USER/MMVS_Linux/MMVS_ProjectFiles_v2"
mkdir -p "$project_root"
cd "$project_root"

svn checkout svn://nastycore/MacroMicroVrService_v2/branches/dev "$project_root"
svn checkout svn://nastycore/MMVS_Additional/branches/dev/engine/Plugins/MMVS_Add "$project_root/UnrealProject/Plugins/GameFeatures/MMVS_Add"
exit
```


## Get Wwise
Wwise Launcher and Wwise are not supported on Linux, so handle Wwise integration on a Windows machine.

1. Follow the following steps in [Prepare-Project-(Windows)](Prepare-Project-(Windows)):
    
    - Get Wwise
    - Get Steam Audio for Wwise (Install Before Integrating Wwise)
    - Integrate Wwise in Project
    - Update Wwise Soundbank
    - Patch Wwise for MMVS

2. Copy the Wwise plugins and soundbank folders from Windows to Linux:

    - [ProjectFolder]/Plugins/Wwise
    - [ProjectFolder]/Plugins/WwiseNiagara
    - [ProjectFolder]/Plugins/WwiseSoundEngine
    - [ProjectFolder]/MMVS_WwiseProject/GeneratedSoundBanks

## Get Cesium Plugin for MMVS
MMVS uses a custom Cesium plugin fork for MMVS.

```bash
cd "$project_root/UnrealProject/Plugins"

# Directly download the branch mmvs_dev into the "CesiumForUnreal" folder
git clone --branch mmvs_dev --depth 1 git@github.com:xavier150/cesium-unreal-for-MMVS.git CesiumForUnreal
```

## Get Kdtree Plugin
MMVS use the Kdtree 1.7.0 plugin for Unreal Engine.

```bash
cd "$project_root/UnrealProject/Plugins"
# 1. Create a temporary folder to clone the minimal structure
git clone --filter=blob:none --no-checkout --branch release/v1.7 git@github.com:nutti/UEPlugin-Kdtree.git temp_kdtree
cd temp_kdtree

# 2. Enable sparse-checkout mode and target only the Kdtree folder
git sparse-checkout init --cone
git sparse-checkout set Kdtree

# 3. Download/extract the files from the branch
git checkout release/v1.7

# 4. Move the Kdtree folder to the final location and clean up everything
mv "Kdtree" "../Kdtree"
cd ..
rm -rf "temp_kdtree"
```


## Get VaRest Plugin
MMVS use the VaRest plugin for Unreal Engine.

```bash
cd "$project_root/UnrealProject/Plugins"

# Directly download the tag v1.2.0 into the "VaRest" folder
git clone --branch v1.2.0 --depth 1 git@github.com:vengaunt/VaRest.git VaRest
```

### Get Assets Cleaner Plugin (Optional)
- Install it from Fab in Unreal Engine 5.4 [Fab link](https://www.fab.com/listings/907039cf-f267-489e-afe4-7e74768e9b7a)
- Then copy the folder "AssetsCleaner" from Unreal Engine 5.4 to the source build in `M:\MMVS_EngineFiles_v2\Engine\Plugins\Marketplace`

## Generate Project Files

Open a terminal and run the project files generation command:
```bash
"$engine_root/UnrealEngine/GenerateProjectFiles.sh" -project="$project_root/UnrealProject/MacroMicroVRService.uproject" -game -engine -vscode
```

### Build Project
* Open "MacroMicroVRService.code-workspace"
* Set LaunchTagEditor (Development)
* Run Build (Ctrl+F5)


# More Information
- Build Unreal Engine from source for VS code (Windows / Linux):  
https://voithos.io/articles/building-unreal-engine-from-source-for-vscode/  

Return to [Dev Notes](Dev-Notes)