# Indicator OS

A MeshCore channel display for the **Seeed SenseCAP Indicator D1L (8 MB ESP32-S3)**. Read incoming messages, see the time and hop count, and scroll through a full-screen feed. The live feed works without Wi-Fi or an SD card.

**v1.0 RC4 · build `f9a3461` · pre-release**

Open **Releases**, select **v1.0 RC4** and expand **Assets**. Start with the Docs ZIP. Choose an installer by what is already running on the device.

| Your device | Download | Effect |
| --- | --- | --- |
| D1L switching from WaddaMesh on Windows 10 or 11 | `Indicator-OS-RC4-Windows.zip` | Verifies a private backup and replaces all ESP32 flash. Creates a new identity. |
| D1L already running a recognised Indicator OS build on macOS | `Indicator-OS-RC4-Mac.zip` | Updates the app in slot 0. Preserves settings and identity. No backup or automatic rollback. |
| Reading or troubleshooting | `Indicator-OS-RC4-Docs.zip` | PDF and text guides for both installers, recovery and everyday use. |
| Building or reviewing the firmware | `Indicator-OS-RC4-Source.zip` | RC4 firmware source with pinned dependencies and BUILD-RC4.txt. |

The Windows package is destructive. **Do not use it for a routine upgrade.** There is no identity import. The Mac package cannot switch a WaddaMesh device. If neither row fits, stop before flashing. GitHub's automatic source downloads reflect the tagged repository. Use the named Source ZIP for the firmware build.

## Before connecting

Confirm the D1L label and attach the correct antenna before power-up. The radio may advertise automatically. The fresh-install preset requests 869.431 MHz, 62.5 kHz bandwidth, SF8, CR 4/8 and 22 dBm. The nominal lower edge is 869.39975 MHz. Check local band edges, antenna gain, power and airtime limits first. Existing Mac installations retain their saved profile.

Both installers need internet access and Python. Python 3.12 is recommended. Follow the matching guide in the Docs ZIP. Check the SHA-256 digest against the release notes before extracting.

## Using RC4

- At **Storage & maps**, tap **Continue** without a card. Map tiles and extended history still need compatible storage.
- Open **Chats → Feed**. Tap the top status bar to enter or leave full screen. Swipe to scroll and tap a message for route details.
- Connect Wi-Fi to synchronise the clock. Check **Settings → Support → About** for the build.

## Testing and support

Software and simulated flash tests passed. Physical Windows installation, WaddaMesh recovery and long-term D1L stability remain unverified. Watch for unexpected taps and screen movement. When reporting problems include your previous firmware, OS, build, SD status and steps to reproduce. **Never upload backups, private keys, passwords or unredacted logs.**

## Credits and licence

Indicator OS is an unofficial derivative of [DeskOS-MeshCore v1.12.2](https://github.com/n30nex/DeskOS-MeshCore/releases/tag/v1.12.2) using [MeshCore](https://github.com/meshcore-dev/MeshCore). See the GPLv3 licence and third-party notices supplied with the downloads. Upstream names and build identifiers remain in the source and acknowledgements.
