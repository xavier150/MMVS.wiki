### Set Variables
Open a new terminal for Project preparation.
```bash
# Ubuntu/Arch Linux
engine_root="/media/$USER/MMVS_EngineFiles"
project_root="/media/$USER/MMVS_ProjectFiles_v2"

# SteamOS with an external drive: use these paths instead
# engine_root="/run/media/$USER/steam_machine_external/MMVS_EngineFiles"
# project_root="/run/media/$USER/steam_machine_external/MMVS_ProjectFiles_v2"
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
svn checkout svn://nastycore/MMVS_Additional/branches/dev/engine/Plugins/MMVS_Add "$project_root/UnrealProject/Plugins/GameFeatures/MMVS_Add"
```

For SteamOS, enter the SVN container from the host terminal:
```bash
distrobox enter mmvs-svn
```
Then, inside the container, set the project path and check out both repositories:
```bash
project_root="/run/media/$USER/steam_machine_external/MMVS_ProjectFiles_v2"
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

## Get Steam Audio Plugin
1. Download v4.8.0 of the Steam Audio plugin for Unreal Engine from the [GitHub release](https://github.com/ValveSoftware/steam-audio/releases/tag/v4.8.0). Download `steamaudio_unreal_x.x.x.zip` and extract its contents.
2. Copy the `SteamAudio` and `SteamAudioWwise` folders from `steamaudio_unreal/unreal` into `$project_root/UnrealProject/Plugins/`.
3. In the `Modules` array of `$project_root/UnrealProject/Plugins/SteamAudio/SteamAudio.uplugin`, add `SteamAudioWwise` to the `AdditionalDependencies` for the `SteamAudio` module.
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
Download the Kdtree 1.3.0 plugin for Unreal Engine from the [GitHub release](https://github.com/nutti/UEPlugin-Kdtree/releases/tag/v1.3.0). Download `Kdtree_UE5.4.0_free.zip` and extract the `Kdtree` folder into `$project_root/UnrealProject/Plugins/`.

## Get VaRest Plugin
Install VaRest from Fab in Unreal Engine 5.4 using the [Fab listing](https://www.fab.com/listings/5b751595-fe3e-4e85-b217-9b5496ab6d3f). Copy the `VaRestPlugin` folder from the Windows Unreal Engine 5.4 installation into `$project_root/UnrealProject/Plugins/`.

## Update Unreal Engine Source Code
Macro Micro VR Service uses a custom source build of Unreal Engine 5.4.  
This script updates the source, but this step will be removed in the future.  
You will then download the custom source from a dedicated repository during the engine preparation step.

Run the script "run_source_engine_update.py"
```bash
cd "$project_root"
python3 "$project_root/Tools/SourceEngineUpdate/run_source_engine_update.py"
```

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