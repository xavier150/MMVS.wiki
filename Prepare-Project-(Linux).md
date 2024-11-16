* Dev Notes: [Dev Notes](https://github.com/xavier150/MMVS/wiki/Dev-Notes)
* Windows: [Prepare Project (Windows)](https://github.com/xavier150/MMVS/wiki/Prepare-Project-(Windows))

### Generate Project Files

Open console from the `/media/[USER]/MMVS_ProjectFiles/Engine` folder.
Update local references with the latest changes from the server:
```cmd
"/media/[USER]/MMVS_EngineFiles/UnrealEngine/GenerateProjectFiles.sh" -project="/media/[USER]/MMVS_ProjectFiles/Engine/MacroMicroVRService.uproject" -game -engine -vscode
```

### Build Project
* Open "UE5.code-workspace"
* Set LaunchTagEditor (Development)
* Run Build (Ctrl+F5)


# More Infos
https://voithos.io/articles/building-unreal-engine-from-source-for-vscode/