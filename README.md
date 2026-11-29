# Rust Build downloads

Public downloads, release notes and update data for **Rust Build**, the standalone map editor for Rust.

- **Downloads:** https://github.com/bmgjet/RustBuildDownloads/releases/latest
- **Release notes:** `notes.json`
- **All published archives** (name, version, size, SHA-256, download URL): `downloads.json`
- **Update check data:** `update/<win64|winarm64|linux|linuxarm64|android>.json`

The editor reads the update file for its platform straight from this repository
(`https://raw.githubusercontent.com/bmgjet/RustBuildDownloads/main/update/<os>.json`).
The website's download buttons point at the release assets here.

Published automatically by `website\tools\publish_github.ps1` (`publish_github.bat`) in
[bmgjet/RustBuild](https://github.com/bmgjet/RustBuild) after a build. The archives are
release assets, so GitHub's download CDN serves them; they are not stored in this git repo.
