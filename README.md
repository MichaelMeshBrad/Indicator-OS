<div align="center">

# Indicator OS

**Standalone, touch-first MeshCore firmware for the Seeed SenseCAP Indicator D1L**

[![Release](https://img.shields.io/badge/release-v1.1-087f8c)](https://github.com/MichaelMeshBrad/Indicator-OS/releases/tag/V1.1) [![Hardware](https://img.shields.io/badge/hardware-D1L%20%7C%208%20MB-34495e)](#supported-hardware) [![License](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE) [![Testing](https://img.shields.io/badge/hardware%20validation-pending-orange)](#release-status)

[**Download firmware**](https://github.com/MichaelMeshBrad/Indicator-OS/releases/tag/V1.1) · [Installation guide](RELEASE-NOTES.md) · [Release notes](RELEASE-NOTES.md) · [Report an issue](https://github.com/MichaelMeshBrad/Indicator-OS/issues)

</div>

---

Indicator OS turns the SenseCAP Indicator D1L into a dedicated MeshCore terminal. Its touch-first interface puts the channel feed at the centre of the experience, so you can follow your local mesh without a connected phone.

## Features

- Full-screen, scrollable channel feed with up to 32 received messages in v1.1.
- Sender, channel, time, hop count and message route information.
- Channel management, inbox and direct messaging.
- Contacts, node tools and SD card-supported mapping and extended history.
- Wi-Fi connectivity for network time and compatible services; the live feed also works offline.

## Download and install

**Latest published release: v1.1 · build `f9caad7`**

Use desktop Chrome or Edge on your computer. Choose **one** package:

| | Update an existing installation | Fresh installation |
| --- | --- | --- |
| Download | [Web UPDATE ZIP](https://github.com/MichaelMeshBrad/Indicator-OS/releases/download/V1.1/Indicator-OS-v1.1-Web-UPDATE.zip) | [Web FRESH ZIP](https://github.com/MichaelMeshBrad/Indicator-OS/releases/download/V1.1/Indicator-OS-v1.1-Web-FRESH.zip) |
| Use when | Indicator OS RC6, v1.0 or v1.0.1 with original partition layout and slot 0 active | Clean install or switching from another firmware |
| Flash address | `0x20000` | `0x0` |
| Data | Preserved on compatible installations | **All ESP32 flash data replaced** |

> **Before you flash:** Read the [installation guide](RELEASE-NOTES.md), confirm the D1L model and save a private backup. Fresh installation creates a new MeshCore identity and removes previous contacts, keys, settings and internal history. If you cannot confirm the update layout and active slot, stop. Do not use the Erase option.

[Open the installation guide →](RELEASE-NOTES.md)


- Confirm the exact D1L model, 8 MB flash, no flash encryption and secure boot off.
- Attach the correct antenna before powering up; the node may advertise automatically.
- Export important data privately, use a reliable USB data cable and stable power.
- Extract the ZIP, read its instructions and verify its SHA-256 against [the release checksums](v1.1/SHA256SUMS).
- Do not proceed if your hardware, prior firmware or partition layout is uncertain.

## Browser flashing

1. Open [ESP Web Tool](https://esptool.spacehuhn.com/) in desktop Chrome or Edge (Mac or Windows). Close any other serial tools.
2. Connect the D1L and confirm the detected chip is ESP32-S3.
3. Save a private full flash backup. Check that it is 8,388,608 bytes; size alone cannot prove recoverability. Stop if the backup fails.
4. Clear stale selections and load just the matching extracted BIN. In the address field marked `0x`, type `20000` for UPDATE or `0` for FRESH. Check the file and offset again.
5. Click Program, keep USB connected and wait for completion. **Do not click Erase.**
6. Disconnect and restart. In Settings → Support → About, verify v1.1 and build `f9caad7`.


## Supported hardware

| Device | Status |
| --- | --- |
| Seeed SenseCAP Indicator D1L, ESP32-S3, 8 MB flash | Target device |
| Other Indicator variants or flash sizes | Not supported by these packages |
| Flash encryption or secure boot enabled | Not supported by these packages |

Use an appropriate antenna and check local radio frequency, power and airtime limits before powering up. Fresh installations use the preset described in the installation guide; existing compatible installations retain their saved profile.

## What's new in v1.1

- Larger channel feed: up to 32 received messages per session.
- Wi-Fi remembers the enabled setting after a temporary connection failure.
- Improved reply display inherited from v1.0.1.

See the [full release notes](https://github.com/MichaelMeshBrad/Indicator-OS/releases/tag/V1.1).

## Release status

The v1.1 release reports 291 automated tests, 4,123 channel message checks and successful simulated browser flashing. Physical flashing and reboot behaviour on a D1L still need confirmation. Treat this build as a testing release until hardware validation is complete.

## Documentation and support

- [Current installation and recovery precautions](RELEASE-NOTES.md)
- [v1.1 SHA-256 checksums and install details](https://github.com/MichaelMeshBrad/Indicator-OS/releases/tag/V1.1)
- The PDF and text guides currently in the repository apply to v1.0 (build `4351620`), not v1.1.
- [Report a bug or suggest a feature](https://github.com/MichaelMeshBrad/Indicator-OS/issues)

## Source and contributions

Indicator OS is distributed under the [GNU General Public License v3.0](LICENSE). **The corresponding firmware source and reproducible build instructions are not currently published in this repository or attached to the v1.1 release.** GitHub's automatically generated source archives contain the tagged repository files, not the full firmware source.

Publishing the corresponding source, dependencies and build instructions for the exact released firmware remains a priority.

## Credits

Indicator OS is an independent community project, based on [DeskOS-MeshCore v1.12.2](https://github.com/n30nex/DeskOS-MeshCore/releases/tag/v1.12.2) and [MeshCore](https://github.com/meshcore-dev/MeshCore), with contributions and development assisted by OpenAI Codex.

See [third-party notices](THIRD_PARTY_NOTICES.md) for upstream libraries, fonts, maps and other attribution. Indicator OS is not an official Seeed Studio or MeshCore release.
