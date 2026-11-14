# DevBridge releases

Release downloads of DevBridge, a print bridge. This repository holds only the
release installers and the install / update scripts. It contains no source
code; it is updated automatically by the release pipeline.

## Install on Windows (PowerShell as Administrator)

```powershell
irm https://raw.githubusercontent.com/zbynekdrlik/devbridge-releases/main/install.ps1 | iex
```

A specific version: set `$env:DEVBRIDGE_VERSION = "v0.8.64"` first.

## Install on macOS

```sh
DEVBRIDGE_VERSION=v0.8.64 curl -fsSL https://raw.githubusercontent.com/zbynekdrlik/devbridge-releases/main/install.sh | bash
```

macOS installers are built on demand, so only some releases carry a `.dmg`.

## Updates

Installed clients check this repository's latest release and install patch
updates on their own (`autoupdate.ps1` / `autoupdate.sh`). Every release
includes a `SHA256SUMS` file that the install scripts verify.
