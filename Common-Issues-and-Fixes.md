## Driver Issues
Make sure to update your drivers, especially your graphics card drivers.

### Nvidia

Nvidia Drivers: https://www.nvidia.com/Download/index.aspx

- Specify your graphics card model and os.

<img src="images/common_issues/nvidia_drivers_page.webp" alt="Nvidia Drivers" width="50%"/>

- Use "Studio Drivers" (More stable)

<img src="images/common_issues/nvidia_studio_drivers.webp" alt="Nvidia Studio Drivers" width="50%"/>

- Download and install the latest version.

### AMD

@TODO: Add AMD drivers instructions


## Game Not Extracted
Make sure to extract the game from the .zip file before running it.  
If you try to run the game without extracting it, it will just not run.

<img src="images/common_issues/extracted_vs_not_extracted.webp" alt="Extracted vs Not Extracted" width="80%"/>

## Corrupted file
Depending on your location and download speed, it is possible that the download will stop before completion.
To avoid this, you can try using the Dropbox Desktop App or MEGA Desktop App to download the game.

- The MacroMicroVrService.exe must have a talon icon.  
If not, it is possible that the .zip file got corrupted during the download.

![Corrupted file example](images/common_issues/file_with_correct_icon.webp)

- The zip file that contains the game is around 10 GB.  
You can check if the downloaded file fit with the expected size on the download page.

<img src="images/common_issues/check_file_size.webp" alt="Check file size" width="80%"/>

## No DLL (Windows)
If you encounter missing DLL issues, try running the Unreal Engine Prerequisite Setup.  
After extracting the game, run the file `UEPrereqSetup_x64.exe` inside `MacroMicroVrService\Engine\Extras\Redist\en-us\`.

<img src="images/common_issues/unreal_engine_prerequisite_setup.webp" alt="Unreal Engine Prerequisite Setup" width="80%"/>

<!-- Discord Channel Topic for trouble-and-community-help:
**Trouble and Community Help**
If you have any trouble with the game, you can ask for help in this channel.
You can also check the common issues and solutions here: https://github.com/xavier150/MMVS/wiki/Common-Issues-and-Fixes

If a issue is become common it can be added to the common issues page. (Contact me if you want to add a common issue)

**More tips**:
- Host a game session: https://github.com/xavier150/MMVS/wiki/Host
- Download and installation: https://github.com/xavier150/MMVS/wiki/Download-and-installation
 -->