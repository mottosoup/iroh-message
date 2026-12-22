# Iroh Messenger

Desktop messenger built with iroh and GPUI. It provides self-sovereign BIP39 accounts, encrypted sync, direct messages, message editing, and one 10 MB attachment per message with previews. Source is private; this repository hosts releases only.

## Download

[Latest release](https://github.com/mottosoup/iroh-message/releases/latest)

| Platform | Asset |
| --- | --- |
| Linux x86-64 | `iroh-messenger-<version>-linux-x86_64.tar.gz` |
| Linux ARM64 | `iroh-messenger-<version>-linux-aarch64.tar.gz` |
| Windows x86-64 | `iroh-messenger-<version>-windows-x86_64.zip` |
| macOS Apple Silicon | `iroh-messenger-<version>-macos-aarch64.tar.gz` |
| macOS Intel | `iroh-messenger-<version>-macos-x86_64.tar.gz` |

Each archive has the binary, README, license, font licenses, and third-party notices. Verify with `SHA256SUMS`.

## Requirements

- Linux x86-64/ARM64: glibc 2.35+, X11 or Wayland with XKB, Vulkan.
- Windows 10/11 x86-64: Direct3D 11.
- macOS 12+: Metal.

Shared libraries are not bundled. There are no installers or `.app` bundles yet.

## Run

Linux and macOS:

```sh
tar -xzf iroh-messenger-<version>-<platform>.tar.gz
cd iroh-messenger-<version>-<platform>
./iroh-messenger
```

Windows:

```powershell
Expand-Archive .\iroh-messenger-<version>-windows-x86_64.zip -DestinationPath .
.\iroh-messenger-<version>-windows-x86_64\iroh-messenger.exe
```

Verify with `sha256sum -c SHA256SUMS` or `Get-FileHash -Algorithm SHA256`.

## Limits

- Pre-alpha; not independently audited. Do not use for sensitive data.
- No Windows ARM64 build or mobile client.
- Builds are not developer-signed. Windows may show a SmartScreen warning; macOS builds are ad-hoc signed and not notarized. If Gatekeeper blocks the binary, run `xattr -dr com.apple.quarantine ./iroh-messenger`.
- Media opens in the system player; Markdown images show as links; previews are read-only and truncated.

## License

The app is MIT-licensed. Fonts are OFL; see `THIRD_PARTY_NOTICES.md` and `licenses/`.
