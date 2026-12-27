# DP IDE — Official Releases

**DP IDE** · *Code Beyond Limits.*

This repository distributes official Windows builds of DP IDE. The application source code, user accounts, credentials and private assets are **not** stored here.

## Download

- [Latest official release](https://github.com/dangphuc466/dp-ide-releases/releases/latest)
- [All releases](https://github.com/dangphuc466/dp-ide-releases/releases)

**Status:** [DP IDE 1.0.9 — Cursor Refinement](https://github.com/dangphuc466/dp-ide-releases/releases/tag/v1.0.9) (Revision 02) is available for Windows x64. [Download the installer](https://github.com/dangphuc466/dp-ide-releases/releases/download/v1.0.9/DP_IDE_1.0.9_r02_Setup.exe) with MinGW and clangd included. Use a short installation path.

## Update mechanism

The app checks the publicly available [latest.json](./latest.json) manifest, compares the semantic version and build revision, and displays the release notes and download option when a newer supported version is available.

The manifest is deliberately marked as `published: false` until the Windows installer is packaged and verified. Clients must not offer downloads unless `published` is `true`, the HTTPS URL is valid, and a SHA-256 checksum is provided.

## Publishing a version

1. Build the Windows installer and test install, launch, update, uninstall and data preservation.
2. Compute SHA-256 for the exact installer file.
3. Create a release with tag `vX.Y.Z` and upload the installer as a release asset.
4. Edit `latest.json`: set `version`, `download_url`, `sha256`, `notes_url`, `size_bytes`, `published: true`.
5. Check that the update dialog detects the release. Verify the installer checksum against the GitHub release digest.

**Important:** Never commit database passwords, service-role keys, user information, or application source ZIP archives to this public repository.
