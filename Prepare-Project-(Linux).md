### Set Variables
Open a new terminal for Project preparation. Use the block that matches your system.
```bash
# Ubuntu/Arch Linux
engine_root="/media/$USER/MMVS_EngineFiles_v2"
project_root="/media/$USER/MMVS_ProjectFiles_v2"
```
```bash
# SteamOS with an external drive
engine_root="/run/media/$USER/MMVS_Linux/MMVS_EngineFiles_v2"
project_root="/run/media/$USER/MMVS_Linux/MMVS_ProjectFiles_v2"
```

On SteamOS, run all the commands on this page from the host terminal. Only the commands prefixed with `distrobox enter mmvs-dev --` run in the container. See [Prepare System (Linux)](Prepare-System-(Linux)).

### Install SVN Client
Before checking out the project, follow the distro-specific SVN setup in [Prepare System (Linux)](Prepare-System-(Linux)).

### Get Project Sources from SVN
Skip this step if the project directory already exists.

The modding files are not included in the main SVN repository because they are not part of the main project and cannot be shared publicly.

For Ubuntu/Debian and Arch Linux:
```bash
mkdir -p "$project_root"
cd "$project_root"
svn checkout svn://nastycore/MacroMicroVrService_v2/branches/dev "$project_root"
svn checkout svn://nastycore/MMVS_Additional/branches/dev/engine/Plugins/GameFeatures/MMVS_Add "$project_root/UnrealProject/Plugins/GameFeatures/MMVS_Add"
svn checkout svn://nastycore/MMVS_Additional/branches/dev/engine/Plugins/Mods/MMVS_Add "$project_root/UnrealProject/Plugins/Mods/MMVS_Add"
```

For SteamOS, run `svn` through the container:
```bash
mkdir -p "$project_root"
cd "$project_root"
distrobox enter mmvs-dev -- svn checkout svn://nastycore/MacroMicroVrService_v2/branches/dev "$project_root"
distrobox enter mmvs-dev -- svn checkout svn://nastycore/MMVS_Additional/branches/dev/engine/Plugins/GameFeatures/MMVS_Add "$project_root/UnrealProject/Plugins/GameFeatures/MMVS_Add"
distrobox enter mmvs-dev -- svn checkout svn://nastycore/MMVS_Additional/branches/dev/engine/Plugins/Mods/MMVS_Add "$project_root/UnrealProject/Plugins/Mods/MMVS_Add"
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
    - [ProjectFolder]/Plugins/WwiseMotionOpenXRHelpers
    - [ProjectFolder]/Plugins/WwiseNiagara
    - [ProjectFolder]/Plugins/WwiseSoundEngine
    - [ProjectFolder]/MMVS_WwiseProject/GeneratedSoundBanks

## Setup MMVS Project with the Auto Setup

``` bash
cd $project_root/Tools/ProjectSetup
python -m project_setup
```

## Get Cesium Plugin and Patch it for MMVS (OLD: now use the auto setup)
MMVS uses a custom Cesium plugin fork for MMVS.

Run the following commands in a Bash terminal. On SteamOS, run them on the host.

1. Download the prebuilt Cesium plugin v2.30.0 for Unreal Engine 5.8
```bash
cd "$project_root/UnrealProject/Plugins"

# Define Cesium plugin download parameters
Cesium_GitTag="v2.30.0"
Cesium_ZipFileName="CesiumForUnreal-58-v2.30.0.zip"
Cesium_zipPath="${TMPDIR:-/tmp}/$Cesium_ZipFileName"
Cesium_extractPath="$project_root/UnrealProject/Plugins"

# Download and extract the Cesium plugin in the MMVS project
curl -L --fail --output "$Cesium_zipPath" \\
    "https://github.com/CesiumGS/cesium-unreal/releases/download/$Cesium_GitTag/$Cesium_ZipFileName"
unzip -o "$Cesium_zipPath" -d "$Cesium_extractPath"
rm "$Cesium_zipPath"
```

2. Apply the MMVS patch to the Cesium plugin
```bash
# Clone the custom Cesium plugin fork for MMVS
cd "$project_root/UnrealProject/Plugins/CesiumForUnreal"
git init
git remote add origin git@github.com:xavier150/cesium-unreal-for-MMVS.git
git fetch origin
git checkout -f -b mmvs_dev origin/mmvs_dev

# Update the engine version to use Unreal Engine 5.8
cd "$project_root/UnrealProject/Plugins/CesiumForUnreal"
plugin="$project_root/UnrealProject/Plugins/CesiumForUnreal/CesiumForUnreal.uplugin"

sed -i 's/^[[:space:]]*"EngineVersion":.*/\t"EngineVersion": "5.8.0",/' "$plugin"

# Fix the submodule URL for the custom fork, then update the submodules
git submodule set-url extern/cesium-native https://github.com/CesiumGS/cesium-native.git
git submodule sync --recursive
git submodule update --init --recursive
```

3. Remove the prebuilt folders so Unreal Engine rebuilds the plugin
```bash
cd "$project_root/UnrealProject/Plugins/CesiumForUnreal"
rm -rf Binaries Intermediate
```

## Get Kdtree Plugin (OLD: now use the auto setup)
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

## Get VaRest Plugin (OLD: now use the auto setup)
MMVS use the VaRest plugin for Unreal Engine.

- Install VaRest following the next commands:
```bash
cd "$project_root/UnrealProject/Plugins"

# Directly download the tag v1.2.0 into the "VaRest" folder
git clone --branch v1.2.0 --depth 1 git@github.com:vengaunt/VaRest.git VaRest
```

VaRest plugin repository still use "Oculus" in PlatformAllowList for VaRest and VaRestEditor. You need to remove it because it is deprecated.

- Open VaRest.uplugin
```bash
code $project_root/UnrealProject/Plugins/VaRest/VaRest.uplugin
```
- And remove "Oculus" lines from the "PlatformAllowList" array for both VaRest and VaRestEditor.

![Oculus lines to remove](images/dev_notes/prepare_project/varest_oculus_lines_to_remove.webp)

## Get Advanced Sessions Plugin (OLD: now use the auto setup)
MMVS uses the Advanced Sessions plugin for Unreal Engine.

<!--
Download the plugin binaries from:
https://vreue4.com/advanced-sessions-binaries
-->
```bash
cd "$project_root/UnrealProject/Plugins"
$asp_branch="5.7-Locked" # Use 5.7 because 5.8 was not yet released

# 1. Create a temporary folder to clone the minimal structure
git clone --filter=blob:none --no-checkout --branch $asp_branch git@github.com:mordentral/AdvancedSessionsPlugin.git temp_advanced_sessions
cd temp_advanced_sessions

# 2. Enable sparse-checkout mode and target only the AdvancedSessions folder
git sparse-checkout init --cone
git sparse-checkout set AdvancedSessions

# 3. Download/extract the files from the branch
git checkout $asp_branch

# 4. Move the AdvancedSessions folder to the final location and clean up everything
mv "AdvancedSessions" "../AdvancedSessions"
cd ..
rm -rf "temp_advanced_sessions"
```

### Get Assets Cleaner Plugin (Optional)
- Install it from Fab in Unreal Engine 5.4 [Fab link](https://www.fab.com/listings/907039cf-f267-489e-afe4-7e74768e9b7a)
- Then copy the folder "AssetsCleaner" from Unreal Engine 5.4 to the source build in `$engine_root/Plugins/Marketplace`

## Generate Project Files
Still in the terminal, run the project files generation command:
```bash
"$engine_root/GenerateProjectFiles.sh" -project="$project_root/UnrealProject/MacroMicroVrService.uproject" -game -engine -vscode
```

### Build Project
* Open "MacroMicroVrService.code-workspace"
* Set LaunchTagEditor (Development)
* Run Build (Ctrl+F5)


# More Information
- Build Unreal Engine from source for VS code (Windows / Linux):  
https://voithos.io/articles/building-unreal-engine-from-source-for-vscode/  

Return to [Dev Notes](Dev-Notes)