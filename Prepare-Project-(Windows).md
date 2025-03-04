* Dev Notes: [Dev Notes](https://github.com/xavier150/MMVS/wiki/Dev-Notes)
* Windows: [Prepare Project (Linux)](https://github.com/xavier150/MMVS/wiki/Prepare-Project-(Linux))

### Generate Project Files

Open console from the `M:\MMVS_ProjectFiles\Engine` folder.
Update local references with the latest changes from the server:
```cmd
"M:\MMVS_EngineFiles\UnrealEngine\GenerateProjectFiles.bat" -project="M:\MMVS_ProjectFiles\Engine\MacroMicroVRService.uproject" -game -engine
```

### Build Project
* Open "UE5.sln"
* Set Development Editor

![image](https://github.com/user-attachments/assets/bf89572f-812f-4218-9772-023c05a500f8)
* Right Click Solution -> Build Solution

# More Infos
https://voithos.io/articles/building-unreal-engine-from-source-for-vscode/