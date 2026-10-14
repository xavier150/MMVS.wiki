### Set Variables
Open a new terminal for Engine preparation.
```bash
# Ubuntu/Arch Linux
engine_root="/media/$USER/MMVS_EngineFiles"
project_root="/media/$USER/MMVS_ProjectFiles_v2"
engine_version="5.4.4-release"

# SteamOS with an external drive: use these paths instead
# engine_root="/run/media/$USER/steam_machine_external/MMVS_EngineFiles"
# project_root="/run/media/$USER/steam_machine_external/MMVS_ProjectFiles_v2"
```

### Get Sources from GitHub
Use the terminal to download and check out the Unreal Engine sources. Skip this section if the repository already exists.
```bash
mkdir -p "$engine_root/UnrealEngine"
cd "$engine_root/UnrealEngine"
git init
git remote add origin git@github.com:EpicGames/UnrealEngine.git
git fetch origin "$engine_version" --depth 1
git checkout -b "$engine_version" FETCH_HEAD
```

### Reset Sources from GitHub
If the source checkout is corrupted or you need to reset it, follow these steps. This removes uncommitted changes, ignored/generated files, and all Git stashes from the Unreal Engine repository.
```bash
cd "$engine_root/UnrealEngine"
git fetch origin "$engine_version" --depth 1
git checkout -b "$engine_version" FETCH_HEAD
git clean -fdx
git reset --hard HEAD
git stash clear
```

Check that the working tree is clean:
```bash
git status
```

To list available tags:
- Press 'Space' to move to the bottom of the page.
- Press the 'q' button to exit interactive mode.
```bash
git tag
```

Before continuing, follow the distro-specific steps in [Prepare System (Linux)](Prepare-System-(Linux)).

### Setup and Generate Project Files
Run the setup and project files generation scripts for Unreal Engine:
```bash
cd "$engine_root/UnrealEngine"
./Setup.sh
./Engine/Build/BatchFiles/Linux/SetupToolchain.sh
# Generate the VS Code workspace
./GenerateProjectFiles.sh -vscode
```

### Set Engine Config
For disabling git check open `BuildConfiguration.xml`
```bash
nano "$engine_root/UnrealEngine/Engine/Saved/UnrealBuildTool/BuildConfiguration.xml"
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
```bash
nano "$engine_root/UnrealEngine/Engine/Config/BaseEngine.ini"
```

And include the following:
```ini
[/Script/SourceCodeAccess.SourceCodeAccessSettings]
PreferredAccessor=VisualStudioCode
```

For speeding up Engine Compiling open `BaseEngine.ini`
```bash
nano "$engine_root/UnrealEngine/Engine/Config/BaseEngine.ini"
```
Search for `WorkerProcessPriority` and change it from `-1` to `1`

### Build Engine
Build the Unreal Editor and shader worker from the engine root directory:
```bash
cd "$engine_root/UnrealEngine"

# Build Unreal Engine
./Engine/Build/BatchFiles/Linux/Build.sh UnrealEditor Linux Development
./Engine/Build/BatchFiles/Linux/Build.sh ShaderCompileWorker Linux Development
# Build UnrealLightmass (MMVS uses CPU Lightmass)
./Engine/Build/BatchFiles/Linux/Build.sh UnrealLightmass Linux Development -verbose
```
OR
* Open "UE5.code-workspace"
* Set Launch UnrealEditor (Development)
* Run Build (Ctrl+F5)

## External Engine Plugins
MMVS uses some external plugins.
The following plugins need to be installed in the engine, not in the project.

Please note: The Fab store is not available on Linux, so download the plugins on Windows first and then copy the files to Linux.
Discussion about Fab on Linux: https://forums.unrealengine.com/t/downloading-3rd-party-plugins-from-fab-in-linux/2086192

### CesiumForUnreal
- Install it from Fab in Unreal Engine 5.4 [Fab link](https://www.fab.com/listings/76c295fe-0dc6-4fd6-8319-e9833be427cd)
- Then copy the `CesiumForUnreal_5.4` folder from the Unreal Engine 5.4 installation to `$engine_root/UnrealEngine/Engine/Plugins/Marketplace/`.

Apply the following source edits.
**Fix the crash error report on a dedicated server**  
1. Open `$engine_root/UnrealEngine/Engine/Plugins/Marketplace/CesiumForUnreal_5.4/Source/CesiumRuntime/Private/ScreenCreditsWidget.cpp` and replace:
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
2. Open `$engine_root/UnrealEngine/Engine/Plugins/Marketplace/CesiumForUnreal_5.4/Source/CesiumRuntime/Private/CesiumGltfPrimitiveComponent.h` and add this to the `UCesiumGltfPrimitiveComponent` class:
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
3. Open `$engine_root/UnrealEngine/Engine/Plugins/Marketplace/CesiumForUnreal_5.4/Source/CesiumRuntime/Private/CesiumGltfPrimitiveComponent.cpp` and replace:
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
4. Open `$engine_root/UnrealEngine/Engine/Plugins/Marketplace/CesiumForUnreal_5.4/Source/CesiumRuntime/Private/CesiumGltfComponent.cpp` and comment out these lines:
```cpp
//pBaseMaterial = pMaterialForGltfPrimitive->Parent.Get(); // LINE 3205
//pUserDesignatedMaterialAsDynamic = nullptr; // LINE 3207
```

### Assets Cleaner - Project Cleaning Tool (Optional)
- Install it from Fab in Unreal Engine 5.4 [Fab link](https://www.fab.com/listings/907039cf-f267-489e-afe4-7e74768e9b7a)
- Then copy the `AssetsCleaner` folder from the Unreal Engine 5.4 installation to `$engine_root/UnrealEngine/Engine/Plugins/Marketplace/`.

### Open Unreal Editor
Open the editor once to compile the base shaders.
```bash
cd "$engine_root/UnrealEngine"
./Engine/Binaries/Linux/UnrealEditor
```
If Unreal crashes in a Wayland session, try:
```bash
SDL_VIDEODRIVER=x11 ./Engine/Binaries/Linux/UnrealEditor
```

# More Information
https://github.com/EpicGames/UnrealEngine
https://youtu.be/Pt8oudvCPUA?si=CVZyrb8ixdmLFTGG
https://voithos.io/articles/building-unreal-engine-from-source-for-vscode/

Return to [Dev Notes](Dev-Notes)