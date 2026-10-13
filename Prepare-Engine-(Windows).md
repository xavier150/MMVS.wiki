### Set PowerShell Variables
Open a new PowerShell window for Engine preparation.
```powershell
$engine_root = "M:\MMVS_EngineFiles"
$project_root = "M:\MMVS_ProjectFiles_v2"
$engine_version = "5.4.4-release"
```

### Get sources from GitHub
Use PowerShell to download and clone the Unreal Engine sources. Skip this section if the repository already exists.
```powershell
# Create engine root directory and navigate into it
mkdir -p $engine_root
cd $engine_root
mkdir UnrealEngine
cd UnrealEngine

# Initialize Git and clone the repository
git init
git remote add origin git@github.com:EpicGames/UnrealEngine.git
git fetch origin $engine_version --depth 1
git checkout -b $engine_version FETCH_HEAD

# Check that the working tree is clean
git status
```

### Reset sources from GitHub
If the source checkout is corrupted or you need to reset it, follow these steps. This removes uncommitted changes and ignored/generated files from the Unreal Engine repository.

```powershell
# Update local references with the latest changes from the server
cd $engine_root/UnrealEngine
git fetch origin $engine_version --depth 1
git checkout -b $engine_version FETCH_HEAD

# Reset all local changes and switch branches
git clean -fdx
git reset --hard HEAD
git stash clear

# Check that the working tree is clean
git status
```
<!--
List available tags and update:
- Press 'Space' to move to the bottom of the page.
- Press the 'q' button to exit interactive mode.
```powershell
git tag
git checkout $engine_version
```
-->

### Setup and Generate Project Files
Run the setup and project files generation scripts for Unreal Engine:
```powershell
.\Setup.bat
.\GenerateProjectFiles.bat
```

### Set Engine Config

To disable the Git status check, open `BuildConfiguration.xml`:
```powershell
notepad "$engine_root\UnrealEngine\Engine\Saved\UnrealBuildTool\BuildConfiguration.xml"
```

Replace its content with:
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

To speed up engine compilation, open `BaseEngine.ini`:
```powershell
notepad "$engine_root\UnrealEngine\Engine\Config\BaseEngine.ini"
```
Search for `WorkerProcessPriority` and change it from `-1` to `1`

### Build Engine
Run these commands:
```powershell
cd $engine_root/UnrealEngine

# Build Unreal Engine
.\Engine\Build\BatchFiles\Build.bat UnrealEditor Win64 Development -waitmutex
.\Engine\Build\BatchFiles\Build.bat ShaderCompileWorker Win64 Development -waitmutex

# Build UnrealLightmass (MMVS uses CPU Lightmass)
.\Engine\Build\BatchFiles\Build.bat UnrealLightmass Win64 Development -verbose
```

You can also build the engine from Visual Studio by following these steps:
* Open "UE5.sln"
* Set Development Editor, Win64, UE5  
    <img width="559" height="32" alt="Build Output Info" src="images/prepare_engine_windows/build_output_info.png" />  
1. Right Click on Solution -> Build Solution
2. Go in Solution/Programs/UnrealLightmass, Right Click -> Build

## External Engine Plugins
MMVS use some external plugins.
The following plugins need to be installed in the engine, not in the project.

### CesiumForUnreal
1. Download the CesiumForUnreal v2.21.0 plugin from GitHub.
	- In [GitHub Releases](https://github.com/CesiumGS/cesium-unreal/releases/tag/v2.21.0) -> CesiumForUnreal-54-SourceOnly-v2.21.0.zip
	- Extract the folder "CesiumForUnreal" directly into `M:\MMVS_EngineFiles\UnrealEngine\Engine\Plugins`

Apply the following source edits.
**Fix crash error report on dedicated server**  
1. Open `M:\MMVS_EngineFiles\UnrealEngine\Engine\Plugins\CesiumForUnreal\Source\CesiumRuntime\Private\ScreenCreditsWidget.cpp` 
2. And replace:
```cpp
UScreenCreditsWidget::UScreenCreditsWidget(
    const FObjectInitializer& ObjectInitializer)
    : UUserWidget(ObjectInitializer) {
  static ConstructorHelpers::FObjectFinder<UFont> RobotoFontObj(
      *UWidget::GetDefaultFontName());
  _font = FSlateFontInfo(RobotoFontObj.Object, 8);
}
```
with
```cpp
UScreenCreditsWidget::UScreenCreditsWidget(
    const FObjectInitializer& ObjectInitializer)
    : UUserWidget(ObjectInitializer) {
#if UE_SERVER
  _font = FCoreStyle::GetDefaultFontStyle("Regular", 8); // Use default Slate font
#else
  static ConstructorHelpers::FObjectFinder<UFont> RobotoFontObj(
      *UWidget::GetDefaultFontName());
  _font = FSlateFontInfo(RobotoFontObj.Object, 8);
#endif
}
```

**Add custom bounds for CesiumGltfPrimitiveComponent**  
1. Open `M:\MMVS_EngineFiles\UnrealEngine\Engine\Plugins\CesiumForUnreal\Source\CesiumRuntime\Private\CesiumGltfPrimitiveComponent.h` 
2. And add inside the class UCesiumGltfPrimitiveComponent, at the end:
```cpp
public:
	// Bound Custom Offset
	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Tag|CesiumOverride")
	FVector BoundCustomOffset = FVector(0.0f, 0.0f, 0.0f);

	// Bound Custom Extend
	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Tag|CesiumOverride")
	FVector BoundCustomExtend = FVector(0.0f, 0.0f, 0.0f);

	// Set custom bound
	UFUNCTION(BlueprintCallable, Category = "Tag|CesiumOverride")
	void SetCesiumBoundOverride(FVector CustomOffset, FVector CustomExtend) {
		BoundCustomOffset = CustomOffset;
		BoundCustomExtend = CustomExtend;
	}
```
3. Open `M:\MMVS_EngineFiles\UnrealEngine\Engine\Plugins\CesiumForUnreal\Source\CesiumRuntime\Private\CesiumGltfPrimitiveComponent.cpp` 
4. And replace:
```cpp
FBoxSphereBounds UCesiumGltfPrimitiveComponent::CalcBounds(
    const FTransform& LocalToWorld) const {
  if (auto bounds = calcBounds(*this, LocalToWorld)) {
    return *bounds;
  }
  return Super::CalcBounds(LocalToWorld);
}
```
with
```cpp
FBoxSphereBounds UCesiumGltfPrimitiveComponent::CalcBounds(
	const FTransform& LocalToWorld) const {
  if (auto bounds = calcBounds(*this, LocalToWorld)) {
	FBoxSphereBounds expandedBounds = *bounds;
	expandedBounds.Origin += BoundCustomOffset; // Move center with offset (Override)
	expandedBounds.BoxExtent += BoundCustomExtend; // Extend box with custom extend (Override)
	return expandedBounds;
  }
  return Super::CalcBounds(LocalToWorld);
}
```

**Fix dynamic material references lost when using LifecycleEventReceiver**  
1. Open `M:\MMVS_EngineFiles\UnrealEngine\Engine\Plugins\CesiumForUnreal\Source\CesiumRuntime\Private\CesiumGltfComponent.cpp`
2. And comment the lines 3204 and 3206
```cpp
      check(pMaterialForGltfPrimitive);
      // pMaterialForGltfPrimitive created above may not have used the
      // suggested pBaseMaterial passed as input
      pBaseMaterial = pMaterialForGltfPrimitive->Parent.Get();
      // may have changed but we don't need it from now on:
      pUserDesignatedMaterialAsDynamic = nullptr;
```

```cpp
      check(pMaterialForGltfPrimitive);
      // pMaterialForGltfPrimitive created above may not have used the
      // suggested pBaseMaterial passed as input
      //pBaseMaterial = pMaterialForGltfPrimitive->Parent.Get();
      // may have changed but we don't need it from now on:
      //pUserDesignatedMaterialAsDynamic = nullptr;
```


### Assets Cleaner - Project Cleaning Tool (Optional)
- Install it from Fab in Unreal Engine 5.4 [Fab link](https://www.fab.com/listings/907039cf-f267-489e-afe4-7e74768e9b7a)
- then copy the folder "AssetsCleaner" from Unreal Engine 5.4 to the source build in `M:\MMVS_EngineFiles\UnrealEngine\Engine\Plugins\Marketplace`

### Open Unreal Editor
Open the editor once to compile the base shaders.
```powershell
cd $engine_root/UnrealEngine
.\Engine\Binaries\Win64\UnrealEditor.exe -log
```

# More Information
https://github.com/EpicGames/UnrealEngine

Return to [Dev Notes](Dev-Notes)