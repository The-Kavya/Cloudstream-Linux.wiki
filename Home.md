# CloudStream Linux Wiki

Welcome to the official documentation for **CloudStream Linux** — a native, low-RAM Linux desktop client inspired by [recloudstream/cloudstream](https://github.com/recloudstream/cloudstream).

> **Notice:** CloudStream Linux does not include any built-in video sources or preinstalled extensions. Any third-party repositories or `.cs3` plugins must be added by the user.

---

## Quick Navigation

| Page | Topics Covered |
| --- | --- |
| **[[Installation]]** | `.deb`, `.tar.gz`, `.rpm`, `AppImage`, Arch `PKGBUILD`, source setup, data folders |
| **[[Extensions & CS3 Bridge|Extensions-and-CS3-Bridge]]** | Adding repositories, how `.cs3` plugins run on Linux JVM, AniList & OpenSubtitles |
| **[[Player & Shortcuts|Player-and-Shortcuts]]** | `libmpv` controls, keyboard shortcuts, intro/outro skip, subtitles, downloads |
| **[[Troubleshooting]]** | Logs, `libmpv2`/`libmpv1`, Java 17 checks, isolated data directories |

---

## Architecture at a Glance

1. **Frontend (`ui/`)**: Python 3 + PyGObject (`GTK 3` + `Cairo`) + `libmpv` ctypes video surface designed to stay responsive even on older hardware.
2. **Plugin Bridge (`cs3-bridge/`)**: Lightweight Kotlin/Java 17 daemon translating Android `.cs3` `.dex` bytecode to JVM bytecode using `dex2jar` alongside Android API compatibility shims.
3. **Storage (`db.py`)**: Local SQLite state for library bookmarks, watch history, search history, settings, and download tracking.

| Install Mode | Data Directory | Downloads Directory |
| --- | --- | --- |
| **System install** (`.deb` / `.rpm` / `/opt/cloudstream-linux`) | `~/.local/share/cloudstream-linux` | `~/Downloads/CloudStream` |
| **Portable / source folder** | `./data` | `./downloads` |
| **Custom override** | `$CLOUDSTREAM_DATA_DIR` | `$CLOUDSTREAM_DOWNLOADS_DIR` |
