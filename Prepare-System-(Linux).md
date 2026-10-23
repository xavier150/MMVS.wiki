# Prepare System (Linux)

This page covers Linux system preparation for the Unreal Engine and project setup guides.

## Create Distrobox Container (SteamOS Only)
To create a Distrobox container for SteamOS, run the following commands from the host terminal:
```bash
distrobox create --name mmvs-dev --image ubuntu:22.04
distrobox enter mmvs-dev -- cat /etc/os-release
```

The container shares your home folder and the removable drives under `/run/media`, so the same paths work on the host and in the container.

You can run a single command in the container without entering it. The command starts in the current host folder, and host variables are expanded before they are sent:
```bash
distrobox enter mmvs-dev -- cmake --version
```

To open an interactive shell in the container instead, run `distrobox enter mmvs-dev`, then `exit` when you are done.

## Install Visual Studio Code

- Download [Visual Studio Code](https://code.visualstudio.com/Download) in **Linux .tar.gz - x64** format for the Steam Deck.
- Save the archive in `~/Downloads`.

***Extract / Install**
``` bash
cd ~/Downloads
tar -xzf code-stable-x64-1791980416.tar.gz
mkdir -p ~/.local/opt
cp -a ~/Downloads/VSCode-linux-x64 ~/.local/opt/vscode
ls -la ~/.local/opt/vscode
```

**Create Desktop Entry**
``` bash
mkdir -p ~/.local/share/applications
cat > ~/.local/share/applications/vscode.desktop <<'EOF'
[Desktop Entry]
Name=Visual Studio Code
Comment=Code editor
Exec=/home/deck/.local/opt/vscode/code %F
Icon=/home/deck/.local/opt/vscode/resources/app/resources/linux/code.png
Terminal=false
Type=Application
Categories=Development;IDE;
StartupNotify=true
EOF
```

**Configure PATH for Bash**  
To use `code` directly in Bash, run this command once to append the PATH configuration to `~/.bashrc`. Skip it if the block is already present:

``` bash
cat >> ~/.bashrc <<'EOF'

case ":$PATH:" in
    *":$HOME/.local/opt/vscode/bin:"*) ;;
    *) export PATH="$HOME/.local/opt/vscode/bin:$PATH" ;;
esac
EOF
```

**Install Visual Studio Extension**  
Still in the terminal
```bash
code --install-extension ms-vscode.cpptools # C/C++ extension for Visual Studio Code
```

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
Use Distrobox to install Subversion in the `mmvs-dev` container instead of modifying the read-only SteamOS system partition:
```bash
distrobox enter mmvs-dev -- sudo apt update
distrobox enter mmvs-dev -- sudo apt install subversion
```

Run the `svn` commands through the container, as shown in [Prepare Project (Linux)](Prepare-Project-(Linux)). Unreal Engine builds run directly on the SteamOS host using `Build.sh`, as described in [Prepare Engine (Linux)](Prepare-Engine-(Linux)).

## Install Build Tools for Cesium
The Cesium plugin is built with CMake and vcpkg. Unreal Engine provides the Clang compiler, so do not install a system compiler for this step.

### Ubuntu/Debian
```bash
sudo apt update
sudo apt install cmake make pkg-config curl zip unzip tar
```

### Arch Linux
```bash
sudo pacman -S cmake make pkgconf curl zip unzip tar
```

### SteamOS
SteamOS does not include CMake, so install the tools in the `mmvs-dev` container:
```bash
distrobox enter mmvs-dev -- sudo apt update
distrobox enter mmvs-dev -- sudo apt install cmake make pkg-config curl zip unzip tar
```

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
Avoid installing Mono in the SteamOS host just for Unreal Engine setup. Mono installed in the `mmvs-dev` container is available only inside that container. It will not satisfy a dependency of Unreal Engine scripts that run on the SteamOS host. If a specific tool requires Mono, run that tool in the container as well.

### Add Swap File for Extra Memory

I do this only on Steam Machine to avoid Unreal Engine getting killed due to insufficient memory.  
This creates a 16 GB swap file at `/home/swap-extra`.

1. Create the swap file
```bash
# Create a 16 GB swap file at /home/swap-extra
sudo dd if=/dev/zero of=/home/swap-extra bs=1M count=16384 conv=excl status=progress

# Set permissions and enable the swap file
sudo chmod 600 /home/swap-extra
sudo mkswap /home/swap-extra
sudo swapon /home/swap-extra

# Verify that the swap file is active
swapon --show
free -h
```

2. Edit /etc/fstab to make the swap file permanent
```bash
code /etc/fstab
```

3. Add the following line at the end of the file:
`/home/swap-extra none swap defaults,nofail 0 0`

4. Save and close the file and check:
```bash
sudo findmnt --verify --verbose
```

# More Information
- [Unreal Engine 5.4 Linux Development Requirements](https://dev.epicgames.com/documentation/en-us/unreal-engine/linux-development-requirements-for-unreal-engine?application_version=5.4)
- [Distrobox Steam Deck Guide](https://distrobox.it/posts/steamdeck_guide/)

Return to [Dev Notes](Dev-Notes)
