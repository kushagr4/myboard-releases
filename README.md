# MyBoard

MyBoard is a local-first workspace for handwriting, notes, mathematics, graphs and PDF annotation. It runs in the browser and as a Windows app. Boards stay on your device: there are no accounts, no uploads and no cloud processing.

This repository distributes MyBoard releases. It holds the files of the web app and the Windows installers. The source code is not public.

## Use it

- **Web:** https://myboard-nu.vercel.app (Chrome or Edge on a desktop).
- **Windows 11 (64-bit):** download the installer from [Releases](../../releases).

## Windows installer

The beta installer is **not code-signed**, so Windows warns that the publisher is unknown:

- Your browser may say the file "isn't commonly downloaded". Choose **Keep**.
- Microsoft Defender SmartScreen may show "Windows protected your PC". Choose **More info**, then **Run anyway**.

Before running the installer, check that it is the published file. In PowerShell, run `Get-FileHash` on it, and compare the result with the SHA-256 listed on the release.

The installer is per user and needs no administrator rights.

- **Upgrading:** your boards are kept.
- **Uninstalling:** your boards are kept unless you tick "Also delete all my boards and images (cannot be undone)".

## Contents

- `web/`: the static web app, served as built, with the security headers in `web/vercel.json`.
- [Releases](../../releases): Windows installers with checksums and release notes.
- `THIRD_PARTY_NOTICES.md`: the open-source components MyBoard includes and their licences.
