# OVO Releases

Public release distribution repository for OVO applications.

## Applications

- **Inkfold (`note`)**
- **Kitavo (`tool`)**
- **Sospace (`pool`)**
- **Filuno (`disk`)**

Download the latest packages from the [Releases](https://github.com/zcy626727/ovo-releases/releases) page or the [official website](https://ovo-cloud-516503.web.app).

## Release Conventions

- Tag format: `<app>-v<version>` (for example, `note-v1.0.1`), grouping all platform packages of the same version into one release.
- Asset naming:
  - Android: `<app>-<version>-<abi>.apk` (`arm64-v8a`, `armeabi-v7a`, `x86` (Tauri), `x86_64`, `universal`)
  - Linux (direct download on the official website only): `<app>-<version>-linux-<arch>.AppImage`
  - Windows: `<app>-<version>-windows-<arch>.exe` (NSIS installer)
  - macOS: `<app>-<version>-macos-universal.dmg` (Intel and Apple silicon)

An Android release requires the universal APK and every ABI listed above for its framework. Windows and Linux include all available builds for `x86_64` and `aarch64`. The macOS DMG must be notarized.

Only direct-download packages belong here. Store submissions (AAB, IPA, MSIX and PKG) stay with their respective stores.

## Automation

Publishing, editing, or deleting a release triggers `.github/workflows/notify-official-web.yml` to notify the official website to refresh its download links.

Required repository secret:

- `OFFICIAL_WEB_DISPATCH_TOKEN`: GitHub PAT with `Contents: Read and write` permission on `zcy626727/official_web`.
