# Iroh Messenger

Experimental desktop messaging client built on [iroh](https://www.iroh.computer/) and GPUI. This is Experiment 003: portable, self-sovereign accounts with multi-device sync.

This repository hosts public release builds and release documentation. The application source is not published here.

## Download

Get the latest builds from the [Releases page](https://github.com/mottosoup/iroh-message/releases/latest). Pick the archive for your platform and architecture:

| Platform | Asset |
| --- | --- |
| Linux x86-64 | `iroh-messenger-<version>-linux-x86_64.tar.gz` |
| Linux ARM64 | `iroh-messenger-<version>-linux-aarch64.tar.gz` |
| Windows x86-64 | `iroh-messenger-<version>-windows-x86_64.zip` |
| macOS Apple Silicon (arm64) | `iroh-messenger-<version>-macos-aarch64.tar.gz` |
| macOS Intel (x86-64) | `iroh-messenger-<version>-macos-x86_64.tar.gz` |

Each archive contains the binary, this README, the MIT license, the bundled font licenses, and third-party notices. A single `SHA256SUMS` file covers every archive in the release.

The builds are dynamically linked and do not bundle system libraries. There are no installers (no `.msi`, `.dmg`, or `.app` bundle) yet.

## Features

- Non-registering accounts backed by a BIP39 recovery phrase and QR.
- Encrypted recovery backups, device pairing, and multi-device sync.
- Direct messages over iroh.
- Message editing and one-file attachments up to 10 MB.
- Content thumbnails and previews for Markdown, text/code, JSON, CSV/TSV, XLSX/XLS/XLSB/ODS, images, links, and video/audio stages.
- Multiple accounts on one device with lossless switching.

## Requirements

- **Linux x86-64 or ARM64:** glibc 2.35 or newer (built on Debian 12), an X11 or Wayland/XWayland session with the XKB libraries, and a Vulkan-capable graphics driver. The shared libraries reported by `ldd` are not bundled.
- **Windows x86-64:** Windows 10 or 11 with a Direct3D 11-capable graphics driver.
- **macOS:** macOS 12 (Monterey) or later on Apple Silicon or Intel, with Metal graphics support. The two architectures use separate archives.

## Install and run

Linux and macOS:

```sh
tar -xzf iroh-messenger-<version>-<platform>.tar.gz
cd iroh-messenger-<version>-<platform>
./iroh-messenger
```

Windows (PowerShell):

```powershell
Expand-Archive .\iroh-messenger-<version>-windows-x86_64.zip -DestinationPath .
.\iroh-messenger-<version>-windows-x86_64\iroh-messenger.exe
```

Verify the downloaded archive against `SHA256SUMS` before running it. On Linux/macOS use `sha256sum -c SHA256SUMS`; on Windows use `Get-FileHash -Algorithm SHA256 <file>` and compare with the matching line.

## Status and limits

- Experiment 003, pre-alpha. No independent audit. Do not use for sensitive data or production.
- Desktop only: Linux (x86-64, ARM64), Windows (x86-64), and macOS (Apple Silicon, Intel). No Windows ARM64 build and no mobile client.
- **Not signed with a developer certificate.** The Windows executable is not code-signed and may trigger a SmartScreen warning. The macOS binaries are ad-hoc signed only and not notarized; Gatekeeper may block the downloaded binary. To run the macOS executable after verifying the checksum, clear the quarantine flag: `xattr -dr com.apple.quarantine ./iroh-messenger`. The macOS releases are plain executables, not `.app` bundles.
- Video and audio playback is delegated to the system player. There is no embedded media decoder.
- Markdown inline images are shown as links, and raw Markdown HTML is displayed as text.
- Preview parsing is read-only and bounded; large files are truncated in the viewer.

## License

The application is released under the MIT License. Bundled fonts are used under the SIL Open Font License; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and the `licenses/` directory.

## Source policy

This repository contains release artifacts only. It is not a source mirror.
