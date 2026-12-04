# Octo releases

Octo is a local tool hub for coordinating AI coding sessions. This repository contains release
downloads only; it does not contain Octo's source code, issues, or development history.

Download the installer for your platform from the latest release:

- macOS Apple Silicon: open `octo-client-vX.Y.Z-macos-arm64.dmg`, copy Octo to Applications, then
  use right-click → Open the first time (the app is not code-signed).
- Windows x64: run `octo-client-vX.Y.Z-win-x64-setup.exe`; SmartScreen may require “More info” →
  “Run anyway” because the installer is not code-signed.

Every release includes `SHA256SUMS`. Verify the checksum of the archive or installer before use.
The built-in updater and install scripts download over HTTPS and verify these checksums.
