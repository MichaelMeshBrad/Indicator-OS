# Indicator OS v1.0 RC4 · D1L test release

**Start with Indicator-OS-RC4-Docs.zip.** Read the matching installation guide before connecting. This unofficial build is for the 8 MB SenseCAP Indicator D1L only.

- **Windows** · Fresh installation for a WaddaMesh tester. Verifies a local backup, then replaces all ESP32 flash if confirmed. **You will get a new identity.** No settings import. Restore.cmd is included for the original device.
- **Mac** · App-only upgrade for recognised Indicator OS builds in slot 0. No backup. Do not use on WaddaMesh.
- **Docs** · Windows and Mac installation, recovery, everyday help and a test checklist in PDF and plain text.
- **Source** · Use Indicator-OS-RC4-Source.zip for the firmware source and dependencies. Start with BUILD-RC4.txt.

## Changes since RC3

Setup can now finish without an SD card, reader bridge or map provider. Press Continue at step 5. Live channel reception works without a card. Map tiles and extended history still require compatible storage. RC3 touch filtering is unchanged.

## Before testing

Attach the correct antenna before power-up. Check local radio limits before installation. The fresh preset is 869.431 MHz, BW 62.5 kHz, SF8, CR 4/8, 22 dBm requested. Its nominal lower edge is 869.39975 MHz. Startup may advertise. Both installers require Python and internet access.

Confirm **Settings → Support → About** shows **v1.0 RC4 / f9a3461**. Test reception without a card, full-screen scrolling, time and hops. Report unintended taps or screen movement. Never attach a flash backup or keys.

Install and restore were simulated. Physical Windows installation and WaddaMesh recovery remain unverified.

## Verify your ZIP

In the download folder, run `Get-FileHash .\Indicator-OS-RC4-Windows.zip -Algorithm SHA256` in Windows PowerShell or `shasum -a 256 Indicator-OS-RC4-Mac.zip` in macOS Terminal. Substitute the filename for other assets. Stop if a digest differs.

```text
6eebb26d7b0a7122b6c89e6a4efff8f753ef2e925d3abead3cecb6fbf9011c90  Indicator-OS-RC4-Docs.zip
d4468345718c99f487e32668b6ca2b7ef77b250d717adc3e75f06e14491c724e  Indicator-OS-RC4-Mac.zip
f8db30feeb388415089070ca9588a56a243db9be6e58657bdecf6b195f9ce158  Indicator-OS-RC4-Source.zip
0f7096a9a3c83bbafb372c840a22e4fb645174ba6dc250c09d41411c3edc243e  Indicator-OS-RC4-Windows.zip
```
