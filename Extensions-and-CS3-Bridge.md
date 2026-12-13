# Extensions & CS3 Bridge

## How `.cs3` Compatibility Works

Android CloudStream plugins are distributed as `.cs3` archives containing Android Dalvik bytecode (`.dex`). On Linux, **CloudStream Linux** avoids Android emulators:

1. `cs3-bridge` extracts `.dex` files from user-installed `.cs3` archives.
2. `dex2jar` (`tools/dex-tools-v2.4`) converts `.dex` into standard JVM `.jar` bytecode cached under `$DATA_DIR/plugin_jars`.
3. Compatibility shims implement upstream `MainAPI`, `NiceHttp`, extraction helpers, and Android utility stubs on a Linux OpenJDK 17 JVM.
4. The GTK 3 UI communicates with the JVM bridge over a local JSON IPC pipe.

## Managing Repositories & Providers

- Open the **Extensions** page in the sidebar to add extension repository URLs or supported shortcodes.
- Choose which individual providers to download, enable, disable, or update.
- In **Home**, switch between enabled providers or browse categories.
- In **Search**, search across **All Providers** (grouped per provider) or filter by a single provider and media type.

## Trackers & External Subtitles

- **AniList**: Optional token sign-in in **Settings** to view and sync your anime list.
- **OpenSubtitles / Subtitle Matching**: Search external subtitles directly inside the player or automatically select preferred subtitle languages configured in **Settings**.
