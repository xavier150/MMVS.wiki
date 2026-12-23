### Set Variables
Open a new PowerShell window for Project preparation.
```powershell
$engine_root = "M:/MMVS_EngineFiles_v2"
$project_root = "M:/MMVS_ProjectFiles_v2"
```

### Install SVN Client
- Download and install TortoiseSVN from https://tortoisesvn.net/downloads.html. 
- Include the command-line client tools so `svn` is available in PowerShell.

### Get Project Sources from SVN
Use PowerShell to check out the project sources from SVN.
```powershell
mkdir -p $project_root
cd $project_root
svn checkout svn://nastycore/MacroMicroVrService_v2/branches/dev $project_root
```

The modding files are not included in the main SVN repository because they are not part of the main project and cannot be shared publicly.

Still in the console after checking out the main project:
```powershell
svn checkout svn://nastycore/MMVS_Additional/branches/dev/engine/Plugins/MMVS_Add "$project_root/UnrealProject/Plugins/MMVS_Add"
svn checkout svn://nastycore/MMVS_Additional/branches/dev/engine/Plugins/Mods/MMVS_Add "$project_root/UnrealProject/Plugins/Mods/MMVS_Add"
svn checkout svn://nastycore/MMVS_Additional/branches/dev/engine/Plugins/GameFeatures/MMVS_Add "$project_root/UnrealProject/Plugins/GameFeatures/MMVS_Add"
```

## Get Wwise
The Wwise plugin is not included and ignored in the main SVN repository.  
The engine-side installation has issues, so I install it in the project instead.

1. Install Audiokinetic Launcher and run it. https://www.audiokinetic.com/en/download/
2. In the left column, click Wwise
3. In "Install A new Version" Section: All -> 2026.1 -> 2026.1.5.9357 -> Install
4. A panel opens. Check **SDK(C++)**
5. Deployment Platforms: Check **Linux**, **Windows**
6. Target Directory: `U:\Wwise[xxx]`
7. Click "Next" and "Install"

### Integrate Wwise in MMVS Project
- Open the Wwise Launcher.
- In the left column, click Unreal Engine, then Open Other.
- Navigate to MMVS UProject `M:\MMVS_ProjectFiles_v2\UnrealProject\MacroMicroVrService.uproject` -> Open.
    In "Recent Unreal Engine Projects", "MacroMicroVrService" should appear. 
- Click "Integrate Wwise in Project..." for MacroMicroVrService.

<img width="50%" alt="Wwise Launcher Open Other" src="images/dev_notes/prepare_project/wwise_launcher_open_other.webp" />

Now, set the following options:
- **Integration Version**: All -> 2025.1 -> 2026.1.5.9357.4769
- **Unreal Engine Version**: 5.8  
- **Wwise SDK**: Keep by default
- **Wwise Project**: Keep by default
- Click "Integrate".

## Update Wwise Soundbank
- Run Audiokinetic Launcher.
- In the left column, click Projects -> Open Other -> 'M:\MMVS_ProjectFiles_v2\UnrealProject\MMVS_WwiseProject'
    This will open Wwise
- Go in Layout -> Soundbank.
- "Generate All"
- Wait for generation to finish, then close Wwise.

## Setup MMVS Project with the Auto Setup

``` powershell
cd $project_root/Tools/ProjectSetup
python -m project_setup
```

## Patch Wwise for MMVS (OLD: now use the auto setup)
We use a custom version of the Wwise Unreal Engine integration for MMVS, so you need to patch the Wwise plugin after integrate it in the project.

```powershell
cd $project_root/UnrealProject/Plugins/Wwise
git init
git remote add origin git@github.com:xavier150/Wwise-for-MMVS.git
git fetch origin
git checkout -f -b mmvs_dev origin/mmvs_dev
```
<!-- OLD Using Build with VS 2022
## Get Cesium Plugin for MMVS and Build It
MMVS uses a custom Cesium plugin fork for MMVS.

- In the PowerShell terminal follow the next steps to get the Cesium plugin for MMVS:
```powershell
cd "$project_root/UnrealProject/Plugins"

# 1. Directly download the branch mmvs_dev into the "CesiumForUnreal" folder
git clone --branch mmvs_dev git@github.com:xavier150/cesium-unreal-for-MMVS.git CesiumForUnreal
cd CesiumForUnreal

# 1.5 Clear previous build if exists
if (Test-Path .\extern\build) { Remove-Item .\extern\build -Recurse -Force } # Clean up previous build if exists

# 2. Fix submodule URL because we using a custom fork, then update submodules
git submodule set-url extern/cesium-native https://github.com/CesiumGS/cesium-native.git
git submodule sync --recursive
git submodule update --init --recursive

# 3. Prepare Build
cd M:\MMVS_ProjectFiles_v2\UnrealProject\Plugins\CesiumForUnreal\extern
$env:VCPKG_PLATFORM_TOOLSET_VERSION = "14.38"
$env:UNREAL_ENGINE_ROOT = $engine_root

# 4. Configure + install Release
cd M:\MMVS_ProjectFiles_v2\UnrealProject\Plugins\CesiumForUnreal\extern
cmake -B build -S . -G "Visual Studio 17 2022" -A x64
cmake --build .\build --config Release --target install
cmake --build .\build --config Debug --target install

# 5. Check if the build produced the expected files
Test-Path .\Source\ThirdParty\include
Test-Path .\Source\ThirdParty\lib\Windows-AMD64-Release

# 5.5 Exit if you forced to use MSVC in VsDevCmd
exit
```
-->

## Get Cesium Plugin and Patch it for MMVS (OLD: now use the auto setup)
MMVS uses a custom Cesium plugin fork for MMVS.

In PowerShell, follow these steps to get the Cesium plugin for MMVS:

1. Download the prebuilt Cesium plugin v2.30.0 for Unreal Engine 5.8
```powershell
cd "$project_root/UnrealProject/Plugins"

# Define Cesium plugin download parameters
$Cesium_GitTag = "v2.30.0"
$Cesium_ZipFileName = "CesiumForUnreal-58-v2.30.0.zip"
$Cesium_zipPath = "$env:TEMP\$Cesium_ZipFileName"
$Cesium_extractPath = "$project_root/UnrealProject/Plugins"

# Download and extract the Cesium plugin in MMVS project
Invoke-WebRequest `
    -Uri "https://github.com/CesiumGS/cesium-unreal/releases/download/$Cesium_GitTag/$Cesium_ZipFileName" `
    -OutFile $Cesium_zipPath
Expand-Archive -Path $Cesium_zipPath -DestinationPath $Cesium_extractPath -Force
```

2. Apply the MMVS patch to the Cesium plugin
```powershell
# Clone the custom Cesium plugin fork for MMVS
cd $project_root/UnrealProject/Plugins/CesiumForUnreal
git init
git remote add origin git@github.com:xavier150/cesium-unreal-for-MMVS.git
git fetch origin
git checkout -f -b mmvs_dev origin/mmvs_dev

# Update the engine version to use Unreal Engine 5.8
cd "$project_root/UnrealProject/Plugins/CesiumForUnreal"
$plugin = "$project_root/UnrealProject/Plugins/CesiumForUnreal/CesiumForUnreal.uplugin"
(Get-Content $plugin) -replace '^\s*"EngineVersion":.*', "`t`"EngineVersion`": `"5.8.0`"," | Set-Content $plugin -Encoding utf8

# Fix the submodule URL for the custom fork, then update the submodules
git submodule set-url extern/cesium-native https://github.com/CesiumGS/cesium-native.git
git submodule sync --recursive
git submodule update --init --recursive
```

3. Remove the prebuilt folders so Unreal Engine rebuilds the plugin
```powershell
cd "$project_root/UnrealProject/Plugins/CesiumForUnreal"
Remove-Item -Path "Binaries" -Recurse -Force
Remove-Item -Path "Intermediate" -Recurse -Force
```

## Get Kdtree Plugin (OLD: now use the auto setup)
MMVS use the Kdtree 1.7.0 plugin for Unreal Engine.

```powershell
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
Move-Item -Path "Kdtree" -Destination "../Kdtree"
cd ..
Remove-Item -Path "temp_kdtree" -Recurse -Force
```

## Get VaRest Plugin (OLD: now use the auto setup)
MMVS use the VaRest plugin for Unreal Engine.

- Install VaRest following the next commands:
```powershell
cd "$project_root/UnrealProject/Plugins"

# Directly download the tag v1.2.0 into the "VaRest" folder
git clone --branch v1.2.0 --depth 1 git@github.com:vengaunt/VaRest.git VaRest
```

VaRest plugin repository still use "Oculus" in PlatformAllowList for VaRest and VaRestEditor. You need to remove it because it is deprecated.

- Open VaRest.uplugin
```powershell
notepad $project_root/UnrealProject/Plugins/VaRest/VaRest.uplugin
```
- And remove "Oculus" lines from the "PlatformAllowList" array for both VaRest and VaRestEditor.

![Oculus lines to remove](images/dev_notes/prepare_project/varest_oculus_lines_to_remove.webp)

## Get Advanced Sessions Plugin (OLD: now use the auto setup)
MMVS uses the Advanced Sessions plugin for Unreal Engine.

<!--
Download the plugin binaries from:
https://vreue4.com/advanced-sessions-binaries
-->
```powershell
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
Move-Item -Path "AdvancedSessions" -Destination "../AdvancedSessions"
cd ..
Remove-Item -Path "temp_advanced_sessions" -Recurse -Force
```

## Get Assets Cleaner Plugin (Optional)
- Install it from Fab in Unreal Engine 5.4 [Fab link](https://www.fab.com/listings/907039cf-f267-489e-afe4-7e74768e9b7a)
- Then copy the folder "AssetsCleaner" from Unreal Engine 5.4 to the source build in `$engine_root/Plugins/Marketplace`

## Generate Project Files
Still in PowerShell, run the following command to generate the project files:
```powershell
cd "$project_root/UnrealProject"
& "$engine_root/GenerateProjectFiles.bat" "-project=$project_root/UnrealProject/MacroMicroVrService.uproject" -game -engine
```

### Install Visual Studio Integration Tool
- Open "MacroMicroVrService.sln" with Visual Studio
    A new tab "Unreal Engine Integration Configuration" will appear.
- Run the checks by clicking the the blue circle arrows.
For the check "Visual Studio Integration Tool Status" it will fail.
- Click "Install to Project".
- Check "Run in the Background".

- Try to make all other checks to green as well.

### Build Project
Still in Visual Studio, follow the steps below to build the project.
* Set Development Editor, Win64, MacroMicroVrService

![Prepare Project Windows](images/dev_notes/prepare_project_windows/prepare_project_windows.webp)
* Right Click Solution -> Build Solution  
    (This will also rebuild the new changes with Cesium, Wwise and source code edits)

Return to [Dev Notes](Dev-Notes)