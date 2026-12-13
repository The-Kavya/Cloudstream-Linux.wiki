# Troubleshooting

## 1. Collect Terminal Logs

Run from a terminal to inspect UI and `[cs3-bridge]` logs:

```bash
cloudstream-linux
```

Or when running from source:

```bash
./cloudstream-linux.sh
```

## 2. `libmpv` Not Found

Install `libmpv2` (newer Debian/Ubuntu/Linux Mint) or `libmpv1` (older releases):

```bash
sudo apt install libmpv2 mpv
```

## 3. `.cs3` Bridge Fails to Start

Verify OpenJDK 17+ is installed:

```bash
java -version
```

If running from source, ensure JARs are built in `cs3-bridge/dist/libs/`:

```bash
cd cs3-bridge && ./gradlew distLibs
```

## 4. Test With a Clean Data Directory

Keep your existing database safe while debugging:

```bash
CLOUDSTREAM_DATA_DIR=/tmp/cs-test-data cloudstream-linux
```

## 5. Third-Party Extension Errors

Errors inside a specific `.cs3` provider (such as an upstream website returning HTML, Cloudflare blocks, or `NoClassDefFoundError` on an unsupported Android UI class) usually come from that third-party extension rather than the core player. Please check whether the upstream extension itself is working before filing a bug report.
