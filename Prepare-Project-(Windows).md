* Dev Notes: [Dev Notes](https://github.com/xavier150/MMVS/wiki/Dev-Notes)
* Linux: [Prepare Project (Linux)](https://github.com/xavier150/MMVS/wiki/Prepare-Project-(Linux))

### Install SVN Client
Download and install TortoiseSVN from https://tortoisesvn.net/downloads.html

### Get project sources from SVN
Open console from `M:\MMVS_ProjectFiles` (Skip if it already exists)
``` bash
svn checkout svn://nastycore/MacroMicroVRService/branches/dev M:\MMVS_ProjectFiles
```

For the modding files the files are not included in the main SVN repo because it not part of the main project and the files can't be shared publicly.

Still in the console from `M:\MMVS_ProjectFiles` run:
``` bash
svn checkout svn://nastycore/MMVS_Additional/branches/dev/engine/Plugins/MMVS_Add "M:\MMVS_ProjectFiles\engine\Plugins\GameFeatures\MMVS_Add"
```

## Get Wwise
The Wwise plugin is not included and ignored in the main SVN repo. 
And the installation on Engine contain issues to I install it on the project side.

- Install Audiokinetic Launcher and run it. https://www.audiokinetic.com/en/download/
- Wwise -> Install A new Version -> All -> 2024.1 -> 2024.1.8.8979 -> Install (I don't use the latest because I need use a compatible version with Unreal Engine 5.4)
- Include SDK(C++) files
- Deployment Platforms: Check Linux, Windows

## Get Steam Audio for Wwise (Need to be done before integrate Wwise in Project)
1. Download the latest version of the Steam Audio Wwise integration: steamaudio_wwise.zip. Extract the contents of this file to any directory of your choosing.
2. Open the Wwise Launcher.
3. In the left column, click Plugins, then click the Add from directory button that appears.
4. In the dialog box that appears, select the wwise subdirectory of the directory you extracted steamaudio_wwise.zip into, then click Select Folder.
More details: https://valvesoftware.github.io/steam-audio/doc/wwise/getting-started.html

## Integrate Wwise in Project
- Open the Wwise Launcher.
- Unreal Engine -> Open Other -> Navigate to MMVS UProject `M:\MMVS_ProjectFiles\engine\MacroMicroVRService.uproject` -> Select it.
- Unreal Engine -> Macro Micro VR Service -> Integrate Wwise in Project...
    Integration Version: All -> 2024.1 -> 2024.1.8.8979.3839
    Unreal Engine Version: 5.4
    Wwise Project: Keep: `M:\MMVS_ProjectFiles\engine\engine_WwiseProject\engine_WwiseProject.wproj`
    Click Integrate.

## Get Steam Audio Plugin
1. Download the Steam Audio plugin for Unreal Engine from https://valvesoftware.github.io/steam-audio
2. Extract "SteamAudio" and "SteamAudioWwise" folders into `M:\MMVS_ProjectFiles\engine\Plugins\`
3. Open `M:\MMVS_ProjectFiles\engine\Plugins\SteamAudio\SteamAudio.uplugin` and add SteamAudioWwise Dependenciesfor SteamAudio module.
```json
    {
      "Name": "SteamAudio",
      "Type": "Runtime",
      "LoadingPhase": "Default",
      "WhitelistPlatforms": [ "Win64", "Linux", "Mac", "Android", "IOS" ],
      "AdditionalDependencies": [ "SteamAudioWwise" ]
    }
```

### Update Unreal Engine Source Code
Macro Micro VR Service use a custom source build of Unreal Engine 5.4  
This script update the source but it the future this step will be removed.  
You will have to directly download the custom source from a specific repo at the prepare engine step.

Run the script "run_source_engine_update.py"
``` bash
py M:\MMVS_ProjectFiles\engine\Other\SourceEngineUpdate\run_source_engine_update.py
```

### Generate Project Files
Open console from the `M:\MMVS_ProjectFiles` folder.
```bash
"M:\MMVS_EngineFiles\UnrealEngine\GenerateProjectFiles.bat" -project="M:\MMVS_ProjectFiles\engine\MacroMicroVRService.uproject" -game -engine
```

### Build Project
* Open "UE5.sln"
* Set Development Editor

![image](https://github.com/user-attachments/assets/bf89572f-812f-4218-9772-023c05a500f8)
* Right Click Solution -> Build Solution

# More Infos
https://voithos.io/articles/building-unreal-engine-from-source-for-vscode/