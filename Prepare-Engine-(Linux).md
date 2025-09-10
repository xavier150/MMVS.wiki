* Dev Notes: [Dev Notes](https://github.com/xavier150/MMVS/wiki/Dev-Notes)
* Windows: [Prepare Engine (Windows)](https://github.com/xavier150/MMVS/wiki/Prepare-Engine-(Windows))

### Get sources from GitHub
Open console from `/media/[USER]/MMVS_EngineFiles` (Skip if it already exists)
```git
git clone git@github.com:EpicGames/UnrealEngine.git
```

### Prepare Files
Open console from the `/media/[USER]/MMVS_EngineFiles/UnrealEngine` folder or move to folder `cd UnrealEngine`
Update local references with the latest changes from the server:
```git
git fetch
```

Reset all local changes and switch branches:
```git
git clean -fdx;
git reset --hard HEAD;
git stash clear;
```

Check is clean with:
```git
git status
```

List available tags and update:
- Press 'Space' to move to the bottom of the page.
- Press the 'q' button to exit interactive mode.
```git
git tag
git checkout 5.4.4-release
```

Prepare Linux
```
sudo apt update
sudo apt install mono-complete
```

Run the setup and project files generation scripts for Unreal Engine:
```
./Setup.sh;
./GenerateProjectFiles.sh ~vscode;
./Engine/Build/BatchFiles/Linux/SetupToolchain.sh;
```

### Set Engine Config
For disabling git check open `BuildConfiguration.xml`
```
nano ./Engine/Saved/UnrealBuildTool/BuildConfiguration.xml
```

And replace its content with:
```xml
<?xml version="1.0" encoding="utf-8" ?>
<Configuration xmlns="https://www.unrealengine.com/BuildConfiguration">
  <ProjectFileGenerator>
    <Format>VisualStudioCode</Format>
  </ProjectFileGenerator>
  <SourceFileWorkingSet> 
    <Provider>None</Provider> 
    <RepositoryPath></RepositoryPath> 
    <GitPath></GitPath> 
  </SourceFileWorkingSet>
</Configuration>
```

For setting IDE on Linux open `BaseEngine.ini`
```
nano ./Engine/Config/BaseEngine.ini
```

And include the following:
```ini
[/Script/SourceCodeAccess.SourceCodeAccessSettings]
PreferredAccessor=VisualStudioCode
```

For speeding up Engine Compiling open `BaseEngine.ini`
```
nano ./Engine/Config/BaseEngine.ini
```
Search for `WorkerProcessPriority` and change it from `-1` to `1`

### Build Engine
Use command
```
make
```
OR
* Open "UE5.code-workspace"
* Set Launch UnrealEditor (Development)
* Run Build (Ctrl+F5)

### Build UnrealLightmass
MMVS use CPU Lightmass.
```
./Engine/Build/BatchFiles/Linux/Build.sh UnrealLightmass Linux Development -verbose
```

### Open Editor
```
./Engine/Binaries/Linux/UnrealEditor
```

# More Infos
https://github.com/EpicGames/UnrealEngine
https://youtu.be/Pt8oudvCPUA?si=CVZyrb8ixdmLFTGG
https://voithos.io/articles/building-unreal-engine-from-source-for-vscode/
