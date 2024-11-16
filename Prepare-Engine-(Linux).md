About Windows: https://github.com/xavier150/MMVS/wiki/Prepare-Engine-(Windows)

### Get sources from GitHub
Open console from `M:\MMVS_EngineFiles` (Skip if it already exists)
```cmd
git clone git@github.com:EpicGames/UnrealEngine.git
```

### Prepare Files
Open console from the `M:\MMVS_EngineFiles\UnrealEngine` folder.
Update local references with the latest changes from the server:
```cmd
git fetch
```

Reset all local changes and switch branches:
```cmd
git clean -fdx
git reset --hard 
```
List available tags and update:
Press the 'q' button to exit from interactive mode.
```cmd
git tag
git checkout 5.4.4-release
```

Run the setup and project files generation scripts for Unreal Engine:
```
./Setup.sh
./GenerateProjectFiles.sh ~vscode
./Engine/Build/BatchFiles/Linux/SetupToolchain.sh
```

### Set Engine Config
Open `BuildConfiguration.xml`
```
nano .\Engine\Saved\UnrealBuildTool\BuildConfiguration.xml
```
