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
svn checkout svn://nastycore/MMVS_Additional/branches/dev/engine/Plugins/MMVS_Add "$project_root/UnrealProject/Plugins/GameFeatures/MMVS_Add"
```

## Get Wwise
The Wwise plugin is not included and ignored in the main SVN repository.  
The engine-side installation has issues, so I install it in the project instead.

1. Install Audiokinetic Launcher and run it. https://www.audiokinetic.com/en/download/
2. In the left column, click Wwise
3. In "Install A new Version" Section: All -> 2025.1 -> 2025.1.11.9262 -> Install
4. A panel opens. Check **SDK(C++)**
5. Deployment Platforms: Check **Linux**, **Windows**
6. Click "Next" and "Install"

### Get Steam Audio for Wwise (Install Before Integrating Wwise)
1. Download the v4.8.1 of the Steam Audio Wwise integration.  
    - In [GitHub v4.8.1](https://github.com/ValveSoftware/steam-audio/releases/tag/v4.8.1), Releases, steamaudio_wwise_4.8.1.zip
    - Extract the contents of this file to any directory of your choosing.
2. Open the Wwise Launcher.
3. In the left column, click Plugins, then click the "Add from directory" button that appears.
4. In the dialog box that appears, select the "wwise" subdirectory of the directory you extracted steamaudio_wwise_4.8.1.zip into, then click "Select Folder".
5. Click "Modify" to complete the installation.

More details: https://valvesoftware.github.io/steam-audio/doc/wwise/getting-started.html

### Integrate Wwise in MMVS Project
- Open the Wwise Launcher.
- In the left column, click Unreal Engine, then Open Other -> Navigate to MMVS UProject `M:\MMVS_ProjectFiles_v2\UnrealProject\MacroMicroVRService.uproject` -> Open.
    In "Recent Unreal Engine Projects", "MacroMicroVRService" should appear. 
- Click "Integrate Wwise in Project..." for MacroMicroVRService.
    Now, set the following options:
    - **Integration Version**: All -> 2025.1 -> 2025.1.11.9262.4509
    - **Unreal Engine Version**: 5.8  
    - **Wwise Project**: Keep by default
    - Click "Integrate".

## Update Wwise Soundbank
- Run Audiokinetic Launcher.
- In the left column, click Projects -> Open Other -> 'M:\MMVS_ProjectFiles_v2\UnrealProject\MMVS_WwiseProject'
    This will open Wwise
- Go in Layout -> Soundbank.
- "Generate All"
- Wait for generation to finish, then close Wwise.

## Patch Wwise for MMVS
We use a custom version of the Wwise Unreal Engine integration for MMVS, so you need to patch the Wwise plugin after integrate it in the project.

```powershell
cd $project_root/UnrealProject/Plugins/Wwise
git init
git remote add origin git@github.com:xavier150/Wwise-for-MMVS.git
git fetch origin
git checkout -f -b mmvs_dev origin/mmvs_dev
```

## Get Cesium Plugin for MMVS and Build It
MMVS uses a custom Cesium plugin fork for MMVS.

- In the PowerShell terminal follow the next steps to get the Cesium plugin for MMVS:
```powershell
cd "$project_root/UnrealProject/Plugins"

# 1. Directly download the branch mmvs_dev into the "CesiumForUnreal" folder
git clone --branch mmvs_dev git@github.com:xavier150/cesium-unreal-for-MMVS.git CesiumForUnreal
cd CesiumForUnreal

# 2. Fix submodule URL because we using a custom fork, then update submodules
git submodule set-url extern/cesium-native https://github.com/CesiumGS/cesium-native.git
git submodule sync --recursive
git submodule update --init --recursive

# 3. Prepare Build
cd $project_root/UnrealProject/Plugins/CesiumForUnreal
$env:UNREAL_ENGINE_ROOT = $engine_root
if (Test-Path .\extern\build) { Remove-Item .\extern\build -Recurse -Force } # Clean up previous build if exists

# 4. Configure + install Release
cmake -S .\extern -B .\extern\build -A x64
cmake --build .\extern\build --config Release --target install
cmake --build .\extern\build --config Debug --target install

# 5. Check if the build produced the expected files
Test-Path .\Source\ThirdParty\include
Test-Path .\Source\ThirdParty\lib\Windows-AMD64-Release
```


## Get Kdtree Plugin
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

## Get VaRest Plugin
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

![Oculus lines to remove](images/prepare_project/varest_oculus_lines_to_remove.png)


## Get Assets Cleaner Plugin (Optional)
- Install it from Fab in Unreal Engine 5.4 [Fab link](https://www.fab.com/listings/907039cf-f267-489e-afe4-7e74768e9b7a)
- Then copy the folder "AssetsCleaner" from Unreal Engine 5.4 to the source build in `M:\MMVS_EngineFiles_v2\Engine\Plugins\Marketplace`

## Generate Project Files
Still in PowerShell, run the following command to generate the project files:
```powershell
cd "$project_root/UnrealProject"
& "$engine_root/GenerateProjectFiles.bat" "-project=$project_root/UnrealProject/MacroMicroVRService.uproject" -game -engine
```

### Install Visual Studio Integration Tool
- Open "MacroMicroVRService.sln" with Visual Studio
    A new tab "Unreal Engine Integration Configuration" will appear.
- Run the checks by clicking the the blue circle arrows.
For the check "Visual Studio Integration Tool Status" it will fail.
- Click "Install to Project".
- Check "Run in the Background".

- Try to make all other checks to green as well.

### Build Project
Still in Visual Studio, follow the steps below to build the project.
* Set Development Editor, Win64, MacroMicroVRService

![Prepare Project Windows](images/prepare_project_windows/prepare_project_windows.png)
* Right Click Solution -> Build Solution  
    (This will also rebuild the new changes with Cesium, Wwise and source code edits)

Return to [Dev Notes](Dev-Notes)