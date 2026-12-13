# Player & Shortcuts

## Embedded `libmpv` Controls

CloudStream Linux embeds `libmpv` directly inside the GTK window with a minimal VLC-style bottom bar that auto-hides during playback:

- **Source & Quality Picker**: Switch streams or mirrors while watching.
- **Subtitles & Audio Tracks**: Toggle tracks, load external OpenSubtitles tracks, or switch audio streams.
- **Aspect Ratio & Speed**: Adjust zoom/ratio scaling and playback speed independently.
- **Lock Mode & Fullscreen**: Lock on-screen controls to avoid accidental clicks, or toggle fullscreen.
- **Intro / Outro Skip & Auto-Next**: Synced markers using AniSkip, IntroDB, and TheIntroDB with configurable auto-next episode prompt.

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `Space` | Play / Pause |
| `Left` / `Right` | Seek backward / forward (configurable 10s–50s in Settings) |
| `Up` / `Down` | Volume up / down |
| `M` | Mute / Unmute |
| `F` / `Esc` | Toggle Fullscreen / Exit Fullscreen |
| `S` | Skip active intro / outro segment |
| `N` / `P` | Next / Previous episode |
| `L` | Lock controls |
| `A` | Cycle audio track |
| `C` | Toggle subtitles |
| `[` / `]` | Playback speed down / up |

*(View the full shortcut reference inside **Settings -> Shortcuts** in the app.)*

## Downloading Media

- Pick a specific stream quality and optional subtitle language when starting a download.
- Configure the target folder in **Settings -> Download Location** (defaults to `~/Downloads/CloudStream` for system installs).
