# Indicator OS v1.1

A MeshCore channel display for the **Seeed SenseCAP Indicator D1L with 8 MB ESP32-S3 flash**. Follow received messages, see the time and hop count, and scroll through the feed in full screen.

**Build `4351620`** retains the RC6 firmware behaviour, including its Wi-Fi changes. This is an independent community release.

## Choose a download

Open **Releases → v1.1 → Assets**. Download the Docs ZIP and choose one installation path. Extract the ZIP before use.

| Device and goal | ZIP filename ending | What happens |
| --- | --- | --- |
| Existing Indicator OS on Mac | `-Mac.zip` | Checks the current firmware and boot slot before updating only the app. No automatic backup. |
| RC6 confirmed in slot 0, desktop Chrome or Edge | `-Web-UPDATE.zip` | Manual app update at **0x20000**. Retains identity and settings on the supported layout. |
| Switching from WaddaMesh on Windows | `-Windows.zip` | Saves and verifies a private backup, then replaces all ESP32 flash. Restore.cmd included. |
| Fresh start in desktop Chrome or Edge | `-Web-FRESH.zip` | Writes all 8 MB at **0x0**. Creates a new identity. |
| Setup, recovery and everyday controls | `-Docs.zip` | PDF and plain-text guides. |
| Firmware source | `-Source.zip` | Pinned dependencies, build configuration and BUILD-v1.0.txt. |

**Both fresh-install options replace all existing ESP32 data**, including the MeshCore identity, contacts, channels, settings and history. Export important data first. There is no automatic migration. The companion RP2040 is unchanged. Check your model before connecting. Use an unencrypted board with secure boot off.

## Browser flashing

[Spacehuhn ESP Web Tool](https://esptool.spacehuhn.com/) needs no Python. Use **Connect**, confirm ESP32-S3 and make a private **Backup**. Check the size is 8,388,608 bytes. A size check alone cannot guarantee recovery. Follow the guide in your Web ZIP. The browser does not check your boot slot or validate the current firmware.

Use one file row and type only the digits in the field marked 0x. For UPDATE enter `20000`. For FRESH enter `0`. Check the filename and address before clicking **Program**. Never click **Erase**. Wait for **Done**, disconnect and restart. Confirm **Settings → Support → About** shows v1.0 and build 4351620.

## Radio and storage

Attach an appropriate antenna before power-up. The D1L may advertise automatically. Fresh settings request 869.431 MHz, 62.5 kHz bandwidth, SF8, CR 4/8 and 22 dBm. The nominal lower edge is 869.39975 MHz. Check local band edges, antenna gain, power and airtime rules before proceeding. Existing installations retain their saved profile.

The live feed works without Wi-Fi or an SD card. Tap Continue at Storage & maps. Map tiles and extended history need compatible storage. Use Settings → Connections → Wi-Fi → Scan to choose a 2.4 GHz network. Wi-Fi and Bluetooth companion mode are mutually exclusive.

## Using the feed

Tap the top status bar to enter or leave full screen. Swipe to scroll. Tap a message for route details. Use Chats → Channels to pin, hide or mute a channel. Connect Wi-Fi for network time.

## Verification and support

Check the release notes for SHA-256 digests. The RC6 baseline was user-tested on a D1L. The v1.0 image and installer checks used software simulation. Physical browser flashing, Windows recovery and long-term operation of this exact build remain unverified. For support, include model, previous firmware, current build, installation method and symptoms. Never post backups, passwords, keys or unredacted logs.

## Credits

Based on [DeskOS-MeshCore v1.12.2](https://github.com/n30nex/DeskOS-MeshCore/releases/tag/v1.12.2) and [MeshCore](https://github.com/meshcore-dev/MeshCore). See LICENSE and THIRD_PARTY_NOTICES.md. The named Source ZIP contains the actual firmware sources. GitHub's automatically generated archives follow the tagged repository.
