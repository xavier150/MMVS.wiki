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