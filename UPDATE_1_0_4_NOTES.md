# DP IDE 1.0.4 · Revision 01 — Release preparation

**Status: draft. The Windows installer has not yet been built and verified.**

## Planned release contents

- Redesigned Check for Update with current/latest version, Build Revision, channel and connection status.
- Theme-aware update icons, checking animation and compact release notes.
- Download progress, speed, size, estimated time remaining, safe cancel/retry and SHA-256 verification.
- Version-first, revision-second update comparison; compatibility with legacy manifests.
- View → Editor font: installed font, size, bold, line spacing, C++/Unicode preview and persisted settings.
- Fix the Remember me checkbox in the sign-in flow.

## Validation completed

- Application built with Qt 6.8.2 / C++20 on Linux.
- 54 automated regression checks passed.
- Actual application GUI tests passed at 100%, 150% and 200% DPI, including expanded update details.
- Compiler self-test and existing responsive-layout suite passed on Linux.
- Installer and uninstaller C# sources compiled for syntax validation; packaging scripts parsed and local manifest helper tested.

## Required before public installer distribution

Build and verify the native Windows installer, test extraction/launch/removal and preserve user data. Upload only the installer and its checksum. Confirm the GitHub asset digest before publishing.

Keep application source code and private assets outside this public repository. Do not change `latest.json` until the Windows release is ready; the current stable channel remains 1.0.3.
