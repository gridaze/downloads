# Gridaze — downloads

Release artifacts for **Gridaze**, the rescue and triage desk for a folder of videos and
pictures. Windows builds live here; the website is https://gridaze.com.

## Current build

**0.54.1** (28 December 2026). Free build; the Pro features unlock with a licence key from
https://gridaze.com/#pricing.

| file | platform | what |
|---|---|---|
| `gridaze-setup-<version>.exe` | Windows 10/11 x64 | per-user installer (no admin): app, Start Menu entry, uninstaller, "Open with" entry; the bundled ffmpeg/ffprobe/mkvmerge and their licences |
| `gridaze-<version>-win64-portable.zip` | Windows 10/11 x64 | the same payload as a zip: unzip anywhere, run `gridaze.exe` |
| `gridaze-<version>-x86_64.AppImage` | Linux x86_64 | chmod +x and run (uses the distribution's ffmpeg/mkvmerge, needs a Chromium-family browser) |
| `gridaze_<version>_amd64.deb` | Debian/Ubuntu | `sudo apt install ./gridaze_<version>_amd64.deb` |
| `gridaze-<version>-linux-x86_64.tar.gz` | Linux x86_64 | binary, desktop entry, icons, README and `install.sh` |
| `SHA256SUMS-<version>.txt` (+ `.sig`) | | sha256 of every artifact (`sha256sum -c`, `certutil -hashfile <file> SHA256` on Windows) |

Both carry the three helper programs Gridaze runs as separate processes — FFmpeg
(`ffmpeg.exe`, `ffprobe.exe`; GPL-3.0) and MKVToolNix (`mkvmerge.exe`; GPL-2.0-or-later,
statically linked Qt under LGPL-3.0) — unmodified upstream builds in a `tools\` folder
beside the app. Their licence texts, notices and the source offer ship with them
(`licences\`, `THIRD-PARTY-NOTICES.md`, `SOURCES.md`); the corresponding source is hosted
at https://github.com/gridaze/third-party-sources/releases/tag/v1.

## Signatures

The Linux artifacts and the checksum file carry detached GPG signatures (`.sig`). The
release key is [gridaze-release-key.asc](https://github.com/gridaze/downloads/releases/download/v0.54.1/gridaze-release-key.asc)
(also at https://gridaze.com/gridaze-release-key.asc) — `Gridaze Releases <hello@gridaze.com>`,
ed25519, fingerprint `EDD1 058E 1E3C 3FB9 AB16 7F2A 2460 1DEC C859 F33A`.

```sh
gpg --import gridaze-release-key.asc
gpg --verify gridaze-0.54.1-x86_64.AppImage.sig gridaze-0.54.1-x86_64.AppImage
gpg --verify SHA256SUMS-0.54.1.txt.sig SHA256SUMS-0.54.1.txt
```

The Windows `.exe` and the portable zip are **not** Authenticode-signed (no certificate
purchase); they are covered by the signed `SHA256SUMS` file instead.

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
