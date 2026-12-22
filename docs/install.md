# Install Indicator OS v1.1

**Target:** Seeed SenseCAP Indicator D1L · ESP32-S3 · 8 MB flash · build `f9caad7`.

Read the [official project release notes](https://github.com/MichaelMeshBrad/Indicator-OS/releases/tag/V1.1) and the `READ-FIRST.txt` inside your selected ZIP before proceeding. Physical flashing of this exact build remains unverified.

## Choose your package

| Package | Use when | Address |
| --- | --- | --- |
| [Web UPDATE](https://github.com/MichaelMeshBrad/Indicator-OS/releases/download/V1.1/Indicator-OS-v1.1-Web-UPDATE.zip) | RC6, v1.0 or v1.0.1 with original partition layout and slot 0 active | `0x20000` |
| [Web FRESH](https://github.com/MichaelMeshBrad/Indicator-OS/releases/download/V1.1/Indicator-OS-v1.1-Web-FRESH.zip) | Clean install or switching from another firmware | `0x0` |

UPDATE writes only the application on the supported layout. Do not use it if you cannot verify the active slot and original partition layout. FRESH overwrites the complete 8 MB ESP32 flash, including identity, private keys, contacts, channel keys, settings and internal history. There is no automatic migration. The RP2040 is unchanged.

## Before you start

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

## Recovery and help

Keep the original full backup private. It may contain credentials and keys. If flashing fails, stop, retain the original backup, check the USB connection and consult the package instructions. Do not attempt an unverified restore or change offsets to guess a fix.

Report symptoms, hardware, previous firmware, intended install type and visible build in [Issues](https://github.com/MichaelMeshBrad/Indicator-OS/issues). Never attach private backups, channel keys, Wi-Fi credentials or unredacted logs.

## Radio settings

A fresh install requests 869.431 MHz, bandwidth 62.5 kHz, SF8, CR 4/8 and 22 dBm. Verify local frequency, band-edge, antenna gain, power and airtime limits before operating. Existing settings are retained on compatible updates.
