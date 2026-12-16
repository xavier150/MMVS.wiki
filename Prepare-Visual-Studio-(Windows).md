Since v0.4.8 MMVS uses Unreal Engine 5.8.
So the previous Visual Studio issues with Unreal Engine 5.4 are gone. Check the previous wiki revision for more details.

## Set Up Visual Studio
For Unreal Engine 5.8.4 on Windows, work with Visual Studio 2022 or 2026.
[Doc](https://dev.epicgames.com/documentation/unreal-engine/setting-up-visual-studio-development-environment-for-cplusplus-projects-in-unreal-engine)  
But Cesium for Unreal need to use Visual Studio 2022. [Doc](https://cesium.com/learn/cesium-unreal/ref-doc/developer-setup-windows.html)  
So we will use Visual Studio 2022.

<!--
### Visual Studio Community 2022
You can't install Visual Studio 2022 from the launcher.
1. Got here [Visual Studio 2022 Release History](https://learn.microsoft.com/fr-fr/visualstudio/releases/2022/release-history) 
2. Download and install Visual Studio Community 2022 (17.14).

3. At installation, select the following workloads:
    - .NET Multi-platform App UI development
    - .NET desktop development
    - Desktop development with C++
    - Game development with C++

4. In **Installation Details** -> **Game development with C++**, enable the following options:
    - C++ profiling tools
    - C++ AddressSanitizer
    - Windows 10 and 11 SDKs
    - Unreal Engine installer
    - Unreal Engine Test Adapter

![Visual Studio Installer](images/dev_notes/prepare_visual_studio_windows/visual_studio_installer_vs2022.webp)

5. In **Language packs**, select English and deselect all other languages to avoid Visual Studio issues.
6. Click **Install** in the lower-right corner.
7. You may get a popup about outdate Win 10 SDK. Ignore it click continue.
-->

### Visual Studio Community 2026
1. Install Visual Studio Community 2026 from the launcher.

2. At installation, select the following workloads:
    - .NET Multi-platform App UI development
    - .NET desktop development
    - Desktop development with C++
    - Game development with C++

3. In **Installation Details** -> **Game development with C++**, enable the following options:
    - C++ profiling tools
    - C++ AddressSanitizer
    - Windows 11 SDKs
    - Unreal Engine installer
    - Unreal Engine Test Adapter

![Visual Studio Installer](images/dev_notes/prepare_visual_studio_windows/visual_studio_installer_vs2026.webp)

4. In **Individual components**, Check the following options:
    - MSCV Build Tools v14.50 for ARM64/ARM64EC
    - MSCV Build Tools v14.50 for x64/x86

![Visual Studio Installer Individual Components](images/dev_notes/prepare_visual_studio_windows/visual_studio_installer_individual_components_vs2026.webp)

4. In **Language packs**, select English and deselect all other languages to avoid Visual Studio issues.
5. Click **Install** in the lower-right corner.

## Additional Visual Studio Settings
If you want to allow Inline Suggestions while in debug mode:
- Tools -> Options to Open the Options dialog.
- Text Editor -> Inline Suggestions -> Preferences
- Enable "Show suggestions while in debug mode".

Turning Off the Error List Window:
- Tools -> Options
- Select Projects and Solutions -> General
- Disable "Always show Error List if build finished with errors".

Use 64-bit IntelliSense engine:
- Tools -> Options
- Text Editor -> C/C++ -> IntelliSense
- Enable "Use 64-bit IntelliSense engine".

## Speed up compilations

1. Navigate to the UnrealBuildTool configuration directory:
%APPDATA%\Unreal Engine\UnrealBuildTool

2. Create or edit the `BuildConfiguration.xml` file with the following content:
```xml
<?xml version="1.0" encoding="utf-8"?>
<Configuration xmlns="https://www.unrealengine.com/BuildConfiguration">
  <BuildConfiguration>
    <MaxParallelActions>32</MaxParallelActions>
    <bAllCores>true</bAllCores>
  </BuildConfiguration>
</Configuration>
```

# More Information
- Visual Studio for Unreal Engine (Windows):  
https://dev.epicgames.com/documentation/en-us/unreal-engine/setting-up-visual-studio-development-environment-for-cplusplus-projects-in-unreal-engine  
- Build Unreal Engine from source for VS Code (Windows / Linux):  
https://voithos.io/articles/building-unreal-engine-from-source-for-vscode/  

Launch Visual Studio Installer in English:
```powershell
cd "C:\Program Files (x86)\Microsoft Visual Studio\Installer"
vs_installer.exe --locale en-US
```

Return to [Dev Notes](Dev-Notes)