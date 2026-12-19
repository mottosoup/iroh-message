# Iroh Messenger

Experimental desktop messaging client built on [iroh](https://www.iroh.computer/) and GPUI. This is Experiment 003: portable, self-sovereign accounts with multi-device sync.

This repository hosts public release builds and release documentation. The application source is not published here.

## Download

Get the latest Linux build from the [Releases page](https://github.com/mottosoup/motto-messenger/releases/latest).

The current release is **Linux x86-64** only. It is a dynamically linked executable and does not bundle its shared libraries.

## Features

- Non-registering accounts backed by a BIP39 recovery phrase and QR.
- Encrypted recovery backups, device pairing, and multi-device sync.
- Direct messages over iroh.
- Message editing and one-file attachments up to 10 MB.
- Content thumbnails and previews for Markdown, text/code, JSON, CSV/TSV, XLSX/XLS/XLSB/ODS, images, links, and video/audio stages.
- Multiple accounts on one device with lossless switching.

## Requirements

- Linux x86-64 with glibc 2.35 or newer (built on Debian 12).
- A graphical desktop session (X11 or Wayland/XWayland) with the XKB libraries.
- A Vulkan-capable graphics stack and driver for the GPUI/wgpu renderer.
- The shared libraries reported by `ldd` on the binary. Release archives do not bundle them.

## Install and run

```sh
tar -xzf iroh-messenger-*.tar.gz
cd iroh-messenger-*
./iroh-messenger
```

Verify the archive with `SHA256SUMS`, which is attached to the release.

## Status and limits

- Experiment 003, pre-alpha. No independent audit. Do not use for sensitive data or production.
- Linux x86-64 only; Windows and macOS are not built or tested here.
- Video and audio playback is delegated to the system player. There is no embedded media decoder.
- Markdown inline images are shown as links, and raw Markdown HTML is displayed as text.
- Preview parsing is read-only and bounded; large files are truncated in the viewer.
- The release binary is unsigned. Verify the checksum before running it.

## License

The application is released under the MIT License. Bundled fonts are used under the SIL Open Font License; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and the `licenses/` directory.

## Source policy

This repository contains release artifacts only. It is not a source mirror.
