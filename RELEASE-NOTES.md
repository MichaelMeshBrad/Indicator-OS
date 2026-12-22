# Indicator OS v1.1 — A bigger channel Feed

**SenseCAP Indicator D1L · ESP32-S3 · 8 MB · Build `f9caad7`**

Once setup is complete, Indicator OS opens directly to **Chats → Feed**. Scroll through up to **32 received channel messages**, up from five. Each card shows the time and hop count. To send a message, open **Inbox** and choose a conversation.

## What changed

- **More room to catch up.** The larger Feed lives in memory. After a restart, the existing saved history can restore up to 16 channel messages, including sent messages.
- **Wi-Fi remembers your choice.** A temporary startup failure no longer saves Wi-Fi as off. If the router stays unavailable after the initial retries, the device checks again once a minute. If an earlier build saved Wi-Fi as off, enable it once in Settings.
- **Reply handling from v1.0.1 is included.** Replies such as `@[Node] text` and `@Node text` appear as separate messages. When a reply has no message ID, the Feed avoids guessing which older message it belongs to. Line breaks and tabs display as spaces.

## Choose one web flasher download

| Download | When to use it | Address | Enter in the 0x field |
| --- | --- | --- | --- |
| `Indicator-OS-v1.1-Web-UPDATE.zip` | Indicator OS RC6, v1.0 or v1.0.1 with the original partition layout and slot 0 active | `0x20000` | `20000` |
| `Indicator-OS-v1.1-Web-FRESH.zip` | Clean install or switching from another firmware such as WaddaMesh | `0x0` | `0` |

**FRESH overwrites all 8 MB of ESP32 flash**, including identity, channel keys, settings and internal history. A new identity is created. UPDATE writes only the application and preserves stored data on compatible installations. If you're unsure which slot is active, stop and verify before flashing.

## Installation

1. Use a standard 8 MB D1L with flash encryption and secure boot off. Attach the correct antenna before powering up. The device may advertise automatically.
2. Extract the ZIP and read `READ-FIRST.txt`. Open the [ESP32 Web Flasher](https://esptool.spacehuhn.com/) in desktop Chrome or Edge. Connect and confirm ESP32-S3.
3. Save a private backup before flashing. Stop if the backup fails. **Do not click Erase.**
4. Load only the extracted BIN at the address above. Verify the offset, click **Program** and keep USB connected until completion.
5. Restart and check **Settings → Support → About** for **v1.1** and build **`f9caad7`**.

The clean install preset is 869.431 MHz, 62.5 kHz bandwidth, SF8, CR 4/8 and 22 dBm requested power. Check local frequency, power and airtime limits before use.

## Verification

291 automated tests and 4,123 channel message checks passed. Both images passed simulated browser flashing. Physical flashing and reboot behaviour still need confirmation on a D1L.