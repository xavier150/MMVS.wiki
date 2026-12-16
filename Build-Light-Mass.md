## Build from Unreal Engine
In Unreal Engine:

### Initial Map Check
- Build -> Map Check
Check the potential issues and fix them before building the lighting.

![Map Check](images/dev_notes/build_cpu_lightmass/map_check.webp)

### Build the HLOD
- Windows -> Hierarchical LOD Outliner
    1. Delete all clusters in the level
    2. Regenerate Clusters
    3. Generate Proxy Meshes
    4. Build All
    5. Save

![Build HLOD](images/dev_notes/build_cpu_lightmass/build_hlod.webp)
- Build -> Map Check
- Play to check if you have HLOD issues on the screen.

### Preview Light build
- Disable Runtime Viewport
- Build -> Lighting Quality -> Preview
- Build -> Build Lighting Only

Now check the light potential issues:
- Windows -> Message Log
    - Lighting Results

![Lighting Results](images/dev_notes/build_cpu_lightmass/lighting_results.webp)

### Build the final lighting
- Restart the build computers.
- Disable Runtime Viewport
- Build -> Lighting Quality -> Production
- Build -> Build All Levels


# Build from Command Line

### Set Variables
Open a new PowerShell window for Engine preparation.
```powershell
$engine_root = "M:\MMVS_EngineFiles_v2"
$project_root = "M:\MMVS_ProjectFiles_v2"
$level = "ConcreteDesert" #ConcreteDesert 
```

### Talas' Cozy House Level (World Partition Level)

```powershell
$level = "TalasCozyHouse"

# Build HLODs (-SetupHLODs is required to create/delete HLOD actors after actors were added, removed or changed;
# -BuildHLODs alone only rebuilds existing HLOD actors and will report "Building 0 HLOD actors")
& "$engine_root\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" "$project_root\UnrealProject\MacroMicroVrService.uproject" "$level" -run=WorldPartitionBuilderCommandlet -Builder=WorldPartitionHLODsBuilder -AllowCommandletRendering -SetupHLODs -BuildHLODs

# Build Static Lighting (Preview)
& "$engine_root\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" "$project_root\UnrealProject\MacroMicroVrService.uproject" "$level" -run=WorldPartitionBuilderCommandlet -Builder=WorldPartitionStaticLightingBuilder -AllowCommandletRendering -Build -QualityLevel=0

# Build Static Lighting (Production)
& "$engine_root\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" "$project_root\UnrealProject\MacroMicroVrService.uproject" "$level" -run=WorldPartitionBuilderCommandlet -Builder=WorldPartitionStaticLightingBuilder -AllowCommandletRendering -Build -QualityLevel=3
```

Add `-abslog="$project_root\UnrealProject\Saved\Logs\<name>.log"` to any command to get a dedicated log file.

### Concrete Desert Level (World Partition Level)

```powershell
$level = "ConcreteDesert"

# Build HLODs
& "$engine_root\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" "$project_root\UnrealProject\MacroMicroVrService.uproject" "$level" -run=WorldPartitionBuilderCommandlet -Builder=WorldPartitionHLODsBuilder -AllowCommandletRendering -SetupHLODs -BuildHLODs
```

### Nano Talas Sole Level (World Partition Level)

```powershell
$level = "NanoTalasSole"

# Build HLODs
& "$engine_root\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" "$project_root\UnrealProject\MacroMicroVrService.uproject" "$level" -run=WorldPartitionBuilderCommandlet -Builder=WorldPartitionHLODsBuilder -AllowCommandletRendering -SetupHLODs -BuildHLODs

# Build Static Lighting
& "$engine_root\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" "$project_root\UnrealProject\MacroMicroVrService.uproject" "$level" -run=WorldPartitionBuilderCommandlet -Builder=WorldPartitionStaticLightingBuilder -AllowCommandletRendering -Build
```

### White Mur Level (World Partition Level)

```powershell
$level = "WhiteMur"

# Build HLODs
& "$engine_root\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" "$project_root\UnrealProject\MacroMicroVrService.uproject" "$level" -run=WorldPartitionBuilderCommandlet -Builder=WorldPartitionHLODsBuilder -AllowCommandletRendering -SetupHLODs -BuildHLODs
```

### MainmenuMap Level (Standard Level)

HLODs Clusters and Static Lighting need to be done in the editor.

Return to [Dev Notes](Dev-Notes)