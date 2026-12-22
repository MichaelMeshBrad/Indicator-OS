# Indicator OS v1.2 — Day and night brightness, wake on RX

**SenseCAP Indicator D1L · ESP32-S3 · 8 MB · Build `c3f27c3`**

Set the Feed to dim at night, sleep when the mesh is quiet and light up when a message arrives. Open **Chats → Display** to try the new controls.

## What changed

- **Day and night brightness.** Tap **Day** or **Night** in Chats → Display to set each level. Auto switches to the lower level from 22:00 to 07:00 local time once the clock is set.
- **Timeout without locking.** The display goes dark after the selected interval. The first tap wakes it without opening the item underneath. Manual Lock remains separate.
- **Wake on RX.** A visible, unmuted channel message or an unmuted direct message can wake the Feed and restart the timeout. Check this switch after upgrading. Quiet Hours and manual Lock still take priority.

## Choose one web flasher download

| Download | When to use it | Address | Enter in the `0x` field |
| --- | --- | --- | --- |
| [Indicator-OS-v1.2-Web-UPDATE.zip](https://github.com/MichaelMeshBrad/Indicator-OS/releases/download/V1.2/Indicator-OS-v1.2-Web-UPDATE.zip) | Indicator OS RC6, v1.0, v1.0.1 or v1.1 with the original partition layout and slot 0 active | `0x20000` | **`20000`** |
| [Indicator-OS-v1.2-Web-FRESH.zip](https://github.com/MichaelMeshBrad/Indicator-OS/releases/download/V1.2/Indicator-OS-v1.2-Web-FRESH.zip) | Clean install or switching from another firmware such as WaddaMesh | `0x0` | **`0`** |

> [!WARNING]
> **UPDATE needs `20000` in the `0x` field.** That’s a 2 followed by **four zeros**. Entering `2000` can overwrite the bootloader and partition table. FRESH uses `0` and replaces all 8 MB of ESP32 flash.

FRESH creates a new identity and removes your existing keys, contacts, settings and internal history. UPDATE preserves stored data on compatible installations. If you cannot confirm the layout and slot, stop.

## Installation

1. Confirm an unencrypted 8 MB D1L with secure boot off. Attach the antenna before powering up. The device may advertise automatically.
2. Extract one ZIP. Read `READ-FIRST.txt` and open the [ESP32 Web Flasher](https://esptool.spacehuhn.com/) in desktop Chrome or Edge. Confirm ESP32-S3.
3. Save a private full backup. Stop if the backup fails. **Do not click Erase.**
4. Load only the matching BIN. Double-check the digits in the `0x` field, click **Program** and keep USB connected until completion.
5. Restart and check **Settings → Support → About** for **v1.2** and build **`c3f27c3`**.

The clean install preset requests 869.431 MHz, 62.5 kHz bandwidth, SF8, CR 4/8 and 22 dBm. Check local frequency, band-edge, power and airtime limits before operating.

[Installation guide](https://github.com/MichaelMeshBrad/Indicator-OS/blob/V1.2/docs/install.md) · [Display and message help](https://github.com/MichaelMeshBrad/Indicator-OS/blob/V1.2/docs/help.md) · [Source availability](https://github.com/MichaelMeshBrad/Indicator-OS/blob/V1.2/docs/source.md)

## Verification

A clean v1.2 installation was confirmed working on a D1L. The build passed 296 automated checks and both browser images passed simulated flashing. We still need to verify that an upgrade preserves settings on a physical D1L and that the device remains stable over extended use.

<details>
<summary>SHA-256 checksums for the ZIP downloads</summary>

```text
777b6831a54f948bc68382b95e592daab361bfdd688a8e9aecea6fdbbea5e4c1  Indicator-OS-v1.2-Web-FRESH.zip
1a731cc2e43a56a6e6f3ee557b51e2f7833ffdbd2616f6f756d3459e59dc232b  Indicator-OS-v1.2-Web-UPDATE.zip
```

</details>
