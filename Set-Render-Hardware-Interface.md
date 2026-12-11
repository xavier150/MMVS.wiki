Macro Micro VR Service will run using DirectX 12 by default on Windows and Vulkan on Linux.
If you wish to use another RHI (Rendering Hardware Interface), you can use these commands:

<html>
<body>
<!--StartFragment-->

Name | Flag or Key-Value Pair | Description
-- | -- | --
-d3d11 | Flag | Run the editor in the DirectX 11 RHI.
-d3d12 | Flag | Run the editor in the DirectX 12 RHI.
-vulkan | Flag | Run the editor in the Vulkan RHI.

<!--EndFragment-->
</body>
</html>

# Windows
Right-click on MacroMicroVrService.exe.
Select "New" and choose "Shortcut".
Provide the path to "MacroMicroVrService.exe" and add options like "-vulkan".
Give the shortcut a name and finish.