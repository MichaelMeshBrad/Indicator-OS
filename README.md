<div align="center">

# Indicator OS

**Standalone, touch-first MeshCore firmware for the Seeed SenseCAP Indicator D1L**

[![Release](https://img.shields.io/badge/release-v1.2-087f8c)](https://github.com/MichaelMeshBrad/Indicator-OS/releases/tag/V1.2) [![Hardware](https://img.shields.io/badge/hardware-D1L%20%7C%208%20MB-34495e)](#supported-hardware) [![License](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE) [![Testing](https://img.shields.io/badge/hardware%20validation-partial-087f8c)](#release-status)

[**Download firmware**](https://github.com/MichaelMeshBrad/Indicator-OS/releases/tag/V1.2) · [Installation guide](docs/install.md) · [Changelog](CHANGELOG.md) · [Report an issue](https://github.com/MichaelMeshBrad/Indicator-OS/issues)

</div>

---

Indicator OS turns the SenseCAP Indicator D1L into a dedicated MeshCore terminal. Its touch-first interface puts the channel feed at the centre of the experience, so you can follow your local mesh without a connected phone.

## Features

- Full-screen, scrollable channel feed with up to 32 received messages per session.
- Sender, channel, time, hop count and message route information.
- Channel management, inbox and direct messaging.
- Contacts, node tools and SD card-supported mapping and extended history.
- Wi-Fi connectivity for network time and compatible services. The live feed also works offline.

## Download and install

**Latest release · v1.2 · build `c3f27c3`**

Use desktop Chrome or Edge on your computer. Choose **one** package.

| | Update an existing installation | Fresh installation |
| --- | --- | --- |
| Download | [Web UPDATE ZIP](https://github.com/MichaelMeshBrad/Indicator-OS/releases/download/V1.2/Indicator-OS-v1.2-Web-UPDATE.zip) | [Web FRESH ZIP](https://github.com/MichaelMeshBrad/Indicator-OS/releases/download/V1.2/Indicator-OS-v1.2-Web-FRESH.zip) |
| Use when | Indicator OS RC6, v1.0, v1.0.1 or v1.1 with original partition layout and slot 0 active | Clean install or switching from another firmware |
| Flash address | `0x20000` | `0x0` |
| Enter in the `0x` field | **`20000`** | **`0`** |
| Data | Preserved on compatible installations | **All ESP32 flash data replaced** |

> [!WARNING]
> **UPDATE needs `20000` in the `0x` field.** That’s a 2 followed by **four zeros**. Entering `2000` can overwrite the bootloader and partition table. FRESH uses `0` and replaces all 8 MB of ESP32 flash.

Read the [installation guide](docs/install.md), confirm the D1L model and save a private backup. Fresh installation creates a new MeshCore identity and removes previous contacts, keys, settings and internal history. If you cannot confirm the update layout and active slot, stop. Do not use the Erase option.

[Open the installation guide →](docs/install.md)

## Supported hardware

| Device | Status |
| --- | --- |
| Seeed SenseCAP Indicator D1L, ESP32-S3, 8 MB flash | Target device |
| Other Indicator variants or flash sizes | Not supported by these packages |
| Flash encryption or secure boot enabled | Not supported by these packages |

Use an appropriate antenna and check local radio frequency, power and airtime limits before powering up. Fresh installations use the preset described in the installation guide. Existing compatible installations retain their saved profile.

## What's new in v1.2

- **Day and night brightness.** Tap **Day** or **Night** in Chats → Display to set each level. Auto switches to the lower level from 22:00 to 07:00 local time once the clock is set.
- **Timeout without locking.** The display goes dark after the selected interval. The first tap wakes it without opening the item underneath. Manual Lock remains separate.
- **Wake on RX.** A visible, unmuted channel message or an unmuted direct message can wake the Feed and restart the timeout. Check this switch after upgrading. Quiet Hours and manual Lock still take priority.

See the [full release notes](https://github.com/MichaelMeshBrad/Indicator-OS/releases/tag/V1.2) and [changelog](CHANGELOG.md).

## Release status

A clean v1.2 installation was confirmed working on a D1L. The build passed 296 automated checks and both browser images passed simulated flashing. We still need to verify that an upgrade preserves settings on a physical D1L and that the device remains stable over extended use.

## Documentation and support

- [Everyday help and display settings](docs/help.md) · [PDF](docs/v1.2/HELP.pdf)
- [Current installation and recovery precautions](docs/install.md)
- [Documentation index and older versions](docs/README.md)
- [v1.2 SHA-256 checksums](docs/v1.2/SHA256SUMS)
- [Hardware testing checklist](docs/testing.md)
- [Report a bug or suggest a feature](https://github.com/MichaelMeshBrad/Indicator-OS/issues/new/choose)

## Source and contributions

Indicator OS is distributed under the [GNU General Public License v3.0](LICENSE). GitHub’s automatic source downloads contain the files in this documentation repository. See the release page for any separately published firmware source.

See [source availability](docs/source.md) and [contributing](CONTRIBUTING.md).

## Credits

Indicator OS is an independent community project, based on [DeskOS-MeshCore v1.12.2](https://github.com/n30nex/DeskOS-MeshCore/releases/tag/v1.12.2) and [MeshCore](https://github.com/meshcore-dev/MeshCore), with contributions and development assisted by OpenAI Codex.

See [third-party notices](THIRD_PARTY_NOTICES.md) for upstream libraries, fonts, maps and other attribution. Indicator OS is not an official Seeed Studio or MeshCore release.
