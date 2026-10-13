## Setup Visual Studio for Unreal Engine 5.4
Microsoft force to users to move on the latest version of visual studio.  
For Unreal Engine 5.4 you need to use Visual Studio **17.8** or at least libs from 17.8 version.

### Visual Studio Enterprise or Professional
If you pay and use Enterprise or Professional version:  
Download from here: https://learn.microsoft.com/en-us/visualstudio/releases/2022/release-history#release-dates-and-build-numbers  
Download, install and use Visual Studio 17.8

### Visual Studio Community
If you use Community version Microsoft force you use 17.14 so the build fail... But you can fix that with the following steps:

- Uninstall Visual Studio and Visual Studio Installer if you already have it installed.
- Download and start install Visual Studio 17.14 (Community Link) 
    -> https://learn.microsoft.com/en-us/visualstudio/releases/2022/release-history#release-dates-and-build-numbers

1) In Workloads check:
    - .NET Multi-platform App UI development
    - NET desktop development
    - Desktop development with C++
    - Game development with C++

2) In Installer’s "Installation Details" -> "Game development with C++" enable the following options:
    - C++ profiling tools
    - C++ AddressSanitizer
    - Windows 10 and 11 SDK
    - Unreal Engine installer
    - Unreal Engine Test Adapter

![Visual Studio Installer](images/prepare_visual_studio_windows/ue5_4/visual_studio_installer_ue5_4.png)

3) In the Individual components tab, search for "MSVC" 
4) Check `MSVC v143 - VS 2022 C++ x64/x86 build tools (v14.38-17.8)` <- This fix the build fail from using 17.14 instead of 17.8  
    Warning: The name may change depending on the Visual Studio language.

![Visual Studio Installer](images/prepare_visual_studio_windows/ue5_4/visual_studio_installer_ue5_4_msbuild.png)

5)  In Language packs, select English, uncheck all the other languages. (Avoid random bugs of Visual Studio)
6) Then click Install in right bottom corner

During the installation you will get a notification about unsupported version.
    Just ignore it and click continue.

### Fix Visual Studio Github issue
Windows update don't install the correct version of the GitHub Protocol Handler and you get an error or crash when try to connect your GitHub account in Visual Studio.

- Check if the path `C:\Program Files (x86)\Microsoft Visual Studio\Shared\GitHubProtocolHandler` is valid.
If valid you can ingnore the next steps and go to "Generate Project Files" step.

For Visual Studio 17.14 Windows should install `Microsoft.VisualStudio.GitHubProtocolHandler.Msi,version=17.14.36015.10`  
But it not, and install `Microsoft.VisualStudio.GitHubProtocolHandler.Msi,version=18.3.11407.131` instead so the GitHub Protocol Handler is not working.  
You can check that in `%ProgramData%\Microsoft\VisualStudio\Packages\` 


- To fix the best way is to manually add the GitHubProtocolHandler files for version 17.14 in the correct path.  
Download `GitHubProtocolHandler.zip` from Github and extract the folder GitHubProtocolHandler in `C:\Program Files (x86)\Microsoft Visual Studio\Shared\`   
--> [GitHubProtocolHandler.zip](https://github.com/xavier150/MMVS/raw/refs/heads/release/DevExtraFiles/WindowsFix/GitHubProtocolHandler_For_VisualStudio17.14/GitHubProtocolHandler.zip)

# More Infos
- Visual Studio for Unreal Engine (Windows):  
https://dev.epicgames.com/documentation/en-us/unreal-engine/setting-up-visual-studio-development-environment-for-cplusplus-projects-in-unreal-engine  
- Build Unreal Engine from source for VS code (Windows / Linux):  
https://voithos.io/articles/building-unreal-engine-from-source-for-vscode/  
- Issue about Visual Studio version for Unreal Engine 5.4 (Windows):  
https://forums.unrealengine.com/t/help-visual-studio-preferred-version-in-5-4/2001249
- Issue with GitHubProtocolHandler in Visual Studio (Windows):  
https://github.com/orgs/community/discussions/159838  
https://developercommunity.visualstudio.com/t/Problem-signing-in-to-Github-Copilot/10909254?moreInfo=true&viewtype=all

Launch Visual Studio Installer in English:
``` bash
cd "C:\Program Files (x86)\Microsoft Visual Studio\Installer"
vs_installer.exe --locale en-US
```

Return to [Dev Notes](Dev-Notes)