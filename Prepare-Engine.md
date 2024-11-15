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

**WINDOWS**
```cmd
.\Setup.bat
.\GenerateProjectFiles.bat
```

**LINUX**
```
./Setup.sh
./GenerateProjectFiles.sh ~vscode
./Engine/Build/BatchFiles/Linux/SetupToolchain.sh
```

### Set Engine Config
Open `BuildConfiguration.xml`  

**WINDOWS**
```
nano .\Engine\Saved\UnrealBuildTool\BuildConfiguration.xml
```
**LINUX**

```
nano ./Engine/Saved/UnrealBuildTool/BuildConfiguration.xml
```

And replace its content with:
```xml
<?xml version="1.0" encoding="utf-8" ?>
<Configuration xmlns="https://www.unrealengine.com/BuildConfiguration">

<SourceFileWorkingSet> 
<Provider>None</Provider> 
<RepositoryPath></RepositoryPath> 
<GitPath></GitPath> 
</SourceFileWorkingSet>
</Configuration>
```

Set IDE on Linux
Open `BaseEngine.ini`

**LINUX**

```
nano ./Engine/Config/BaseEngine.ini
```

And include the following:
```ini
[/Script/SourceCodeAccess.SourceCodeAccessSettings]
PreferredAccessor=VisualStudioCode
```

**WINDOWS**  
Build Engine
->Open "UE5.sln"
->Set Development Editor
->Right Click Solution -> Build Solution

- Download the last Clang for Unreal Engine. (Cross-Compile Toolchain) Restart if first install or changes
https://dev.epicgames.com/documentation/en-us/unreal-engine/linux-development-requirements-for-unreal-engine?application_version=5.4

**LINUX**  
Build Engine
->Open "UE5.code-workspace"
```
make
./Engine/Binaries/Linux/UnrealEditor
```

# More Infos
https://github.com/EpicGames/UnrealEngine