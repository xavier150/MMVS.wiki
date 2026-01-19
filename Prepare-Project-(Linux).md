* Dev Notes: [Dev Notes](https://github.com/xavier150/MMVS/wiki/Dev-Notes)
* Windows: [Prepare Project (Windows)](https://github.com/xavier150/MMVS/wiki/Prepare-Project-(Windows))

### Install SVN Client
``` bash
sudo apt update
sudo apt install subversion
```

### Get project sources from SVN
Open console from `/media/$USER/macro_micro_vr_service/MMVS_ProjectFiles` (Skip if it already exists)
``` bash
svn checkout svn://nastycore/MacroMicroVRService/branches/dev /media/$USER/macro_micro_vr_service/MMVS_ProjectFiles/engine
```

For the modding files the files are not included in the main SVN repo because it not part of the main project and the files can't be shared publicly.

Still in the console from `/media/$USER/macro_micro_vr_service/MMVS_ProjectFiles` run:
``` bash
svn checkout svn://nastycore/MMVS_Additional/branches/dev/engine/Plugins/MMVS_Add "/media/$USER/macro_micro_vr_service/MMVS_ProjectFiles/engine/Plugins/GameFeatures/MMVS_Add"
```

## Get Wwise Plugins (Temporary for search and development)
The Wwise plugin is not included and ignored in the main SVN repo. 
And the installation on Engine contain issues to I install it on the project side.

- Install Audiokinetic Launcher and run it. https://www.audiokinetic.com/en/download/
- Wwise -> Install A new Version -> All -> 2024.1 -> 2024.1.8.8979 -> Install (I don't use the latest because I need use a compatible version with Unreal Engine 5.4)
- Include SDK(C++) files
- Deployment Platforms: Check Linux, Windows
Still in the launcher: 
- Unreal Engine -> Open Other -> Navigate to MMVS UProject `/media/$USER/macro_micro_vr_service/MMVS_ProjectFiles/engine/MacroMicroVRService.uproject` -> Select it.
- Unreal Engine -> Macro Micro VR Service -> Integrate Wwise in Project...
    Integration Version: All -> 2024.1 -> 2024.1.8.8979.3839
    Unreal Engine Version: 5.4
    Wwise Project: Keep: `/media/$USER/macro_micro_vr_service/MMVS_ProjectFiles/engine/engine_WwiseProject/engine_WwiseProject.wproj`
    Click Integrate.

### Update Unreal Engine Source Code
Macro Micro VR Service use a custom source build of Unreal Engine 5.4  
This script update the source but it the future this step will be removed.  
You will have to directly download the custom source from a specific repo at the prepare engine step.

Run the script "run_source_engine_update.py"
``` bash
python /media/$USER/macro_micro_vr_service/MMVS_ProjectFiles/Engine/Other/SourceEngineUpdate/run_source_engine_update.py
```

### Generate Project Files

Open console from the `/media/$USER/macro_micro_vr_service/MMVS_ProjectFiles` folder.
```bash
"/media/$USER/macro_micro_vr_service/UnrealEngine/GenerateProjectFiles.sh" -project="/media/$USER/macro_micro_vr_service/MMVS_ProjectFiles/engine/MacroMicroVRService.uproject" -game -engine -vscode
```

### Build Project
* Open "MacroMicroVRService.code-workspace"
* Set LaunchTagEditor (Development)
* Run Build (Ctrl+F5)


# More Infos
https://voithos.io/articles/building-unreal-engine-from-source-for-vscode/