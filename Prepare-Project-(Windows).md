* Dev Notes: [Dev Notes](https://github.com/xavier150/MMVS/wiki/Dev-Notes)
* Linux: [Prepare Project (Linux)](https://github.com/xavier150/MMVS/wiki/Prepare-Project-(Linux))

### Install SVN Client
Download and install TortoiseSVN from https://tortoisesvn.net/downloads.html

### Get project sources from SVN
Open console from `M:\MMVS_ProjectFiles` (Skip if it already exists)
``` bash
svn checkout svn://nastycore/MacroMicroVRService/branches/dev M:\MMVS_ProjectFiles
```

For the modding files the files are not included in the main SVN repo because it not part of the main project and the files can't be shared publicly.

Still in the console from `M:\MMVS_ProjectFiles` run:
``` bash
svn checkout svn://nastycore/MMVS_Additional/branches/dev/engine/Plugins/MMVS_Add "M:\MMVS_ProjectFiles\engine\Plugins\GameFeatures\MMVS_Add"
```

## Get Wwise
The Wwise plugin is not included and ignored in the main SVN repo. 
And the installation on Engine contain issues to I install it on the project side.

- Install Audiokinetic Launcher and run it. https://www.audiokinetic.com/en/download/
- Wwise -> Install A new Version -> All -> 2024.1 -> 2024.1.8.8898 -> Install (I don't use the latest because I need use a compatible version with Unreal Engine 5.4)
- Include SDK(C++) files
- Deployment Platforms: Check Linux, Windows

## Get Steam Audio for Wwise (Need to be done before integrate Wwise in Project)
1. Download the latest version of the Steam Audio Wwise integration: steamaudio_wwise.zip. Extract the contents of this file to any directory of your choosing.
2. Open the Wwise Launcher.
3. In the left column, click Plugins, then click the Add from directory button that appears.
4. In the dialog box that appears, select the wwise subdirectory of the directory you extracted steamaudio_wwise.zip into, then click Select Folder.
More details: https://valvesoftware.github.io/steam-audio/doc/wwise/getting-started.html

## Integrate Wwise in Project
- Open the Wwise Launcher.
- Unreal Engine -> Open Other -> Navigate to MMVS UProject `M:\MMVS_ProjectFiles\engine\MacroMicroVRService.uproject` -> Select it.
- Unreal Engine -> Macro Micro VR Service -> Integrate Wwise in Project...  
    **Integration Version**: All -> 2024.1 -> 2024.1.8.8898.3839  
    **Unreal Engine Version**: 5.4  
    **Wwise Project**: Keep: `M:\MMVS_ProjectFiles\engine\MMVS_WwiseProject\MMVS_WwiseProject.wproj`  
    Click Integrate.

## Patch Wwise for MMVS
We use a custom version of the Wwise Unreal Engine integration for MMVS, so you need to patch the Wwise plugin after integrate it in the project.

``` bash
cd /d M:/MMVS_ProjectFiles/engine/plugins/Wwise
git init
git remote add origin https://github.com/xavier150/Wwise-for-MMVS.git
git fetch origin
git checkout -f -b mmvs-wwise-2024 origin/mmvs-wwise-2024
```

## Get Steam Audio Plugin
1. Download the Steam Audio plugin for Unreal Engine from https://valvesoftware.github.io/steam-audio
2. Extract "SteamAudio" and "SteamAudioWwise" folders into `M:\MMVS_ProjectFiles\engine\Plugins\`
3. Open `M:\MMVS_ProjectFiles\engine\Plugins\SteamAudio\SteamAudio.uplugin` and add SteamAudioWwise dependencies for SteamAudio module.
```json
    {
      "Name": "SteamAudio",
      "Type": "Runtime",
      "LoadingPhase": "Default",
      "WhitelistPlatforms": [ "Win64", "Linux", "Mac", "Android", "IOS" ],
      "AdditionalDependencies": [ "SteamAudioWwise" ]
    }
```

## Update Unreal Engine Source Code
Macro Micro VR Service use a custom source build of Unreal Engine 5.4  
This script update the source but it the future this step will be removed.  
You will have to directly download the custom source from a specific repo at the prepare engine step.

Run the script "run_source_engine_update.py"
``` bash
py M:\MMVS_ProjectFiles\engine\Other\SourceEngineUpdate\run_source_engine_update.py
```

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

![Visual Studio Installer](images/prepare_project_windows/ue5_4/visual_studio_installer_ue5_4.png)  

3) In the Individual components tab, search for "MSVC" 
4) Check "MSVC v143 - VS 2022 C++ x64/x86 build tools (v14.38-17.8)"     <---- This fix the build fail from using 17.14 instead of 17.8

![Visual Studio Installer](images/prepare_project_windows/ue5_4/visual_studio_installer_ue5_4_msbuild.png)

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

## Generate Project Files
Open console from the `M:\MMVS_ProjectFiles` folder.
```bash
"M:\MMVS_EngineFiles\UnrealEngine\GenerateProjectFiles.bat" -project="M:\MMVS_ProjectFiles\engine\MacroMicroVRService.uproject" -game -engine
```

### Build Project
* Open "MacroMicroVRService.sln"
* Set Development Editor

![Prepare Project Windows](images/prepare_project_windows/prepare_project_windows.png)
* Right Click Solution -> Build Solution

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