# Gridaze — downloads

Release artifacts for **Gridaze**, the rescue and triage desk for a folder of videos and
pictures. Windows builds live here; the website is https://gridaze.com.

## Current build

**0.54.0** (28 December 2026). Free build; the Pro features unlock with a licence key from
https://gridaze.com/#pricing.

| file | what |
|---|---|
| `gridaze-setup-<version>.exe` | Windows 10/11 64-bit, per-user installer (no admin): app, Start Menu entry, uninstaller, "Open with" file association |
| `gridaze-<version>-win64-portable.zip` | the same payload as a zip: unzip anywhere, run `gridaze.exe`, nothing written to the registry |
| `SHA256SUMS-<version>.txt` | sha256 of each artifact (`sha256sum -c` on Linux, `certutil -hashfile <file> SHA256` on Windows) |

Both carry the three helper programs Gridaze runs as separate processes — FFmpeg
(`ffmpeg.exe`, `ffprobe.exe`; GPL-3.0) and MKVToolNix (`mkvmerge.exe`; GPL-2.0-or-later,
statically linked Qt under LGPL-3.0) — unmodified upstream builds in a `tools\` folder
beside the app. Their licence texts, notices and the source offer ship with them
(`licences\`, `THIRD-PARTY-NOTICES.md`, `SOURCES.md`); the corresponding source is hosted
at https://github.com/gridaze/third-party-sources/releases/tag/v1.

## What changed

Every release gets an entry at https://gridaze.com/changelog (newest first), and the
release notes below say what moved. The About tab in the app has a **Check for updates**
button (off by default; switch it on in Settings ▸ Simple) that reads
https://gridaze.com/version.json.

## Install

1. Run `gridaze-setup-<version>.exe` (or unzip the portable build and run `gridaze.exe`).
2. Gridaze opens its welcome card; pick a folder of clips.
3. Nothing else is installed: no service, no driver, no background updater, no telemetry.
   Settings live in `%APPDATA%\kela`, the cache and the trash in `%LOCALAPPDATA%\kela`.

The installer is not code-signed yet, so Windows SmartScreen will show "Windows protected
your PC" on first run — **More info → Run anyway** (the portable zip is the alternative).

## What this repository is not

It is not the source repository: it carries the release binaries and their checksums only.
The third-party source for the bundled tools is in
[`gridaze/third-party-sources`](https://github.com/gridaze/third-party-sources).

Questions: hello@gridaze.com
