# Installation

Download installers from **[GitHub Releases](https://github.com/The-Kavya/Cloudstream-Linux/releases)**.

## Debian / Ubuntu / Linux Mint (`.deb`)

```bash
sudo apt update
sudo apt install ./cloudstream-linux_*.deb
```

Launch **CloudStream Linux** from your application menu or run:

```bash
cloudstream-linux
```

## Portable Archive (`.tar.gz`)

Extract and run without modifying system directories:

```bash
tar -xzf cloudstream-linux-*-linux-x86_64.tar.gz
cd cloudstream-linux-*/
./cloudstream-linux.sh
```

Or install into `~/.local/opt/cloudstream-linux` with a desktop menu entry:

```bash
./install.sh --local
```

## Fedora / RHEL (`.rpm`)

```bash
sudo dnf install ./cloudstream-linux-*.rpm
```

## AppImage

```bash
chmod +x CloudStream-Linux-*.AppImage
./CloudStream-Linux-*.AppImage
```

Ensure host runtime packages (`mpv`/`libmpv`, `python3-gi`/`gtk3`, and OpenJDK 17+) are installed if your distro does not include them by default.

## Arch Linux (`PKGBUILD`)

```bash
git clone https://github.com/The-Kavya/Cloudstream-Linux.git
cd Cloudstream-Linux/packaging
makepkg -si
```

## Build & Run from Source

1. Install dependencies (Debian/Ubuntu/Mint):
   ```bash
   sudo apt install python3 python3-gi python3-gi-cairo gir1.2-gtk-3.0 gir1.2-gdkpixbuf-2.0 python3-requests libmpv2 mpv openjdk-17-jre
   ```
2. Build `cs3-bridge`:
   ```bash
   cd cs3-bridge
   ./gradlew distLibs
   cd ..
   ```
3. Launch:
   ```bash
   ./cloudstream-linux.sh
   ```
