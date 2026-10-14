### Set PowerShell Variables
Open a new PowerShell window for Project preparation.
```powershell
$engine_root = "M:\MMVS_EngineFiles"
$project_root = "M:\MMVS_ProjectFiles_v2"
```

### Install SVN Client
- Download and install TortoiseSVN from https://tortoisesvn.net/downloads.html. 
- Include the command-line client tools so `svn` is available in PowerShell.

### Get project sources from SVN
Use PowerShell to check out the project sources from SVN.
```powershell
mkdir -p $project_root
cd $project_root
svn checkout svn://nastycore/MacroMicroVrService_v2/branches/dev $project_root
```

The modding files are not included in the main SVN repository because they are not part of the main project and cannot be shared publicly.

Still in the console after checking out the main project:
```powershell
svn checkout svn://nastycore/MMVS_Additional/branches/dev/engine/Plugins/MMVS_Add "$project_root\UnrealProject\Plugins\GameFeatures\MMVS_Add"
```

## Get Wwise
The Wwise plugin is not included and ignored in the main SVN repository.  
The engine-side installation has issues, so I install it in the project instead.

- Install Audiokinetic Launcher and run it. https://www.audiokinetic.com/en/download/
- Wwise -> Install A new Version -> All -> 2024.1 -> 2024.1.8.8898 -> Install (I don't use the latest because I need use a compatible version with Unreal Engine 5.4)
- Include SDK(C++) files
- Deployment Platforms: Check **Linux**, **Windows**

## Get Steam Audio for Wwise (Install Before Integrating Wwise)
1. Download the v4.8.0 of the Steam Audio Wwise integration.  
    - In [GitHub v4.8.0](https://github.com/ValveSoftware/steam-audio/releases/tag/v4.8.0), Releases, steamaudio_wwise_x.x.x.zip
    - Extract the contents of this file to any directory of your choosing.
2. Open the Wwise Launcher.
3. In the left column, click Plugins, then click the "Add from directory" button that appears.
4. In the dialog box that appears, select the "wwise" subdirectory of the directory you extracted steamaudio_wwise.zip into, then click "Select Folder".

More details: https://valvesoftware.github.io/steam-audio/doc/wwise/getting-started.html

## Integrate Wwise in Project
- Open the Wwise Launcher.
- Unreal Engine -> Open Other -> Navigate to MMVS UProject `M:\MMVS_ProjectFiles_v2\UnrealProject\MacroMicroVRService.uproject` -> Open.
- Unreal Engine -> Macro Micro VR Service -> Integrate Wwise in Project...  
    Now, set the following options:
    - **Integration Version**: All -> 2024.1 -> 2024.1.8.8898.3839  
    - **Unreal Engine Version**: 5.4  
    - **Wwise Project**: Keep by default
    - Click "Integrate".

## Update Wwise Soundbank
- Run Audiokinetic Launcher.
- Projects -> Open Other -> 'M:\MMVS_ProjectFiles_v2\UnrealProject\MMVS_WwiseProject'
    This will open Wwise
- Go in Layout -> Soundbank.
- "Generate All"
- Wait for generation to finish, then close Wwise.

## Patch Wwise for MMVS
We use a custom version of the Wwise Unreal Engine integration for MMVS, so you need to patch the Wwise plugin after integrate it in the project.

```powershell
cd $project_root\UnrealProject\Plugins\Wwise
git init
git remote add origin git@github.com:xavier150/Wwise-for-MMVS.git
git fetch origin
git checkout -f -b mmvs-wwise-2024 origin/mmvs-wwise-2024
```

## Get Steam Audio Plugin
1. Download the v4.8.0 of the Steam Audio plugin for Unreal Engine.
    - In [GitHub v4.8.0](https://github.com/ValveSoftware/steam-audio/releases/tag/v4.8.0), Releases, steamaudio_unreal_x.x.x.zip
    - Extract the contents of this file to any directory of your choosing.
2. From steamaudio_unreal\unreal, copy the "SteamAudio" and "SteamAudioWwise" folders into `M:\MMVS_ProjectFiles_v2\UnrealProject\Plugins\`
3. In the `Modules` array of `M:\MMVS_ProjectFiles_v2\UnrealProject\Plugins\SteamAudio\SteamAudio.uplugin`, add `SteamAudioWwise` to the `AdditionalDependencies` for the `SteamAudio` module.
```json
    {
      "Name": "SteamAudio",
      "Type": "Runtime",
      "LoadingPhase": "Default",
      "WhitelistPlatforms": [ "Win64", "Linux", "Mac", "Android", "IOS" ],
      "AdditionalDependencies": [ "SteamAudioWwise" ]
    }
```

## Get Kdtree Plugin
Download the Kdtree 1.3.0 plugin for Unreal Engine.
- In [GitHub Kdtree Plugin](https://github.com/nutti/UEPlugin-Kdtree/releases/tag/v1.3.0) -> 
Kdtree_UE5.4.0_free.zip.
- Extract the folder "Kdtree" directly into `M:\MMVS_ProjectFiles_v2\UnrealProject\Plugins\`

## Get VaRest Plugin
- Install it from Fab in Unreal Engine 5.4 [Fab link](https://www.fab.com/listings/5b751595-fe3e-4e85-b217-9b5496ab6d3f)
- Then copy the `VaRestPlugin` folder from the Unreal Engine 5.4 installation into `M:\MMVS_ProjectFiles_v2\UnrealProject\Plugins\`.

## Update Unreal Engine Source Code
Macro Micro VR Service uses a custom source build of Unreal Engine 5.4.  
This script updates the source, but this step will be removed in the future.  
You will then download the custom source from a dedicated repository during the engine preparation step.

Run the script "run_source_engine_update.py"
```powershell
cd "$project_root"
py $project_root\Tools\SourceEngineUpdate\run_source_engine_update.py
```

## Generate Project Files
Still in PowerShell, run the following command to generate the project files:
```powershell
& "$engine_root\UnrealEngine\GenerateProjectFiles.bat" "-project=$project_root\UnrealProject\MacroMicroVRService.uproject" -game -engine
```

### Install Visual Studio Integration Tool
- Open "MacroMicroVRService.sln" with Visual Studio
    A new tab "Unreal Engine Integration Configuration" will appear.
- Run the checks by clicking the the blue circle arrows.

For the check "Visual Studio Integration Tool Status" it will fail.
- Click "Install to Project".
- Check "Run in the Background".

### Build Project
Still in Visual Studio, follow the steps below to build the project.
* Set Development Editor, Win64, MacroMicroVRService

![Prepare Project Windows](images/prepare_project_windows/prepare_project_windows.png)
* Right Click Solution -> Build Solution  
    (This will also rebuild the new changes with Cesium, Wwise and source code edits)

Return to [Dev Notes](Dev-Notes)