# Prepare System (Linux)

This page covers Linux system preparation for the Unreal Engine and project setup guides.

## Install SVN Client

### Ubuntu/Debian
```bash
sudo apt update
sudo apt install subversion
```

### Arch Linux
```bash
sudo pacman -S subversion
```

### SteamOS
Use Distrobox to install Subversion in an Ubuntu container instead of modifying the SteamOS system partition. Create the container once, then enter it to install Subversion:
```bash
distrobox create --name mmvs-svn --image ubuntu:22.04
distrobox enter mmvs-svn
sudo apt update
sudo apt install subversion
exit
```

To use the container later, run `distrobox enter mmvs-svn` and execute the `svn checkout` commands from inside it. Distrobox gives the container access to the host's removable storage. Unreal Engine builds run directly on the SteamOS host using `Build.sh`, as described in [Prepare Engine (Linux)].

## Prepare Unreal Engine Tools

The Unreal Engine 5.4 Linux documentation does not list Mono as a prerequisite. `Setup.sh` downloads the native toolchain, so do not install Mono unless a specific tool in your workflow asks for it.

### Ubuntu/Debian
If a tool explicitly requires Mono:
```bash
sudo apt update
sudo apt install mono-complete
```

### Arch Linux
If a tool explicitly requires Mono:
```bash
sudo pacman -S mono
```

### SteamOS
Avoid installing Mono in the SteamOS host just for Unreal Engine setup. Mono installed in the `mmvs-svn` container is available only inside that container; it will not satisfy a dependency of Unreal Engine scripts run on the SteamOS host. If a specific tool requires Mono, use an Ubuntu container to run that tool as well.

# More Information
- [Unreal Engine 5.4 Linux Development Requirements](https://dev.epicgames.com/documentation/en-us/unreal-engine/linux-development-requirements-for-unreal-engine?application_version=5.4)
- [Distrobox Steam Deck Guide](https://distrobox.it/posts/steamdeck_guide/)

Return to [Dev Notes](Dev-Notes)
