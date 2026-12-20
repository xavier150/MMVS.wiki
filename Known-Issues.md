# v0.4.8

## Linux Wayland - mouse input does not register

**The Issue**  
Mouse clicks and keyboard navigation may stop working on Arch Linux running GNOME/Wayland. The main menu, keyboard input, and other keyboard interactions may remain visible and usable, while mouse clicks are ignored.

This issue may be related to the **SDL3 Changes**: https://dev.epicgames.com/documentation/unreal-engine/updating-unreal-engine-on-linux-to-sdl3

**Temporary workaround:**  
Add the following to the Steam launch options:

```bash
-sdlvideodriver=x11
```
This forces the game to use X11 through XWayland instead of the native Wayland backend.

## General Rendering Issues
- Broken Mirror reflections: https://discord.com/channels/575033486927331369/1351716322865844255

# v0.4.7 and Older Versions

## VR Rendering Issues
- Eye border: https://discord.com/channels/575033486927331369/1430971988444446720 (To test in v0.4.8)
- Dynamic Light Render: https://discord.com/channels/575033486927331369/1292156632297504830 (To test in v0.4.8)
- Black Light Render: https://discord.com/channels/575033486927331369/1430976845238767687 (To test in v0.4.8)
- Twitching Elements: https://discord.com/channels/575033486927331369/1430988227845820558 (To test in v0.4.8)

## Linux Specific Issues
- Light rendering issue in mouth (Hardware Ray Tracing only): https://discord.com/channels/575033486927331369/1483203522890829915  
(Fixed with v0.4.8)

## Gameplay Issues
- Talas put micro inside the floor: https://discord.com/channels/575033486927331369/1558363554778849400
(Fixed with v0.4.7)

## Other visual issues
- Cobble tail and ears can go crazy.  
(Fixed with v0.4.8)