Since v0.4.8 MMVS uses Unreal Engine 5.8.
So the previous Visual Studio issues with Unreal Engine 5.4 are gone. Check the previous wiki revision for more details.

## Set Up Visual Studio for Unreal Engine 5.8
For Unreal Engine 5.8.3 on Windows, you need Visual Studio Community 2026 (version 18.0) or later.
[Version Compatibility](https://dev.epicgames.com/documentation/unreal-engine/setting-up-visual-studio-development-environment-for-cplusplus-projects-in-unreal-engine)

### Visual Studio Community 2026
Install Visual Studio Installer and then use it to install Visual Studio Community 2026.

1. At installation, select the following workloads:
    - .NET Multi-platform App UI development
    - .NET desktop development
    - Desktop development with C++
    - Game development with C++

2. In **Installation Details** -> **Game development with C++**, enable the following options:
    - C++ profiling tools
    - C++ AddressSanitizer
    - Windows 10 and 11 SDK
    - Unreal Engine installer
    - Unreal Engine Test Adapter

![Visual Studio Installer](images/prepare_visual_studio_windows/ue5_8/visual_studio_installer_ue5_8.png)

4. In **Language packs**, select English and deselect all other languages to avoid Visual Studio issues.
5. Click **Install** in the lower-right corner.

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