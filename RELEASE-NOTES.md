# Indicator OS v1.0 · SenseCAP Indicator D1L

Build `4351620` carries forward RC6 with the final version label. Highlights include a channel-first feed, full-screen scrolling, time and hop count, optional SD storage, selectable Wi-Fi networks and automatic retry.

**Use the 8 MB D1L only. Attach the antenna and check local radio limits before power-up.** The fresh preset requests 869.431 MHz, BW 62.5 kHz, SF8, CR 4/8 and 22 dBm. The lower nominal edge is 869.39975 MHz. The unit may advertise at startup.

## Install

- **Existing Indicator OS on Mac** — use the guarded Mac ZIP. It checks compatibility and updates only the app. No automatic backup.
- **WaddaMesh on Windows** — use the Windows ZIP for a verified local backup before a fresh install. Python 3.12 recommended.
- **Browser, no Python** — extract the matching Web ZIP and follow READ-FIRST. In [Spacehuhn](https://esptool.spacehuhn.com/) use Backup and keep the file private. Use one BIN and never click Erase.
  - **Web-UPDATE** only for a known RC6 slot 0 installation. Enter `20000` in the hex field.
  - **Web-FRESH** writes the complete 8 MB at `0`. Both fresh paths replace your identity and all ESP32 data. There is no migration.
- **Docs** contains all guides. **Source** contains the matching build tree and pinned dependencies.

Check Settings → Support → About for v1.0 / 4351620. The browser write path and installers were tested in simulation. This exact release still needs on-device verification.

## SHA-256

Use `shasum -a 256 filename.zip` on Mac or `Get-FileHash filename.zip -Algorithm SHA256` in PowerShell. Stop if the result differs.

```text
bc128ccf801424b3ac3bb8be31c5809cf7080001c48907a480ea37b499adb490  Indicator-OS-v1.0-Docs.zip
94ff13632d957d8c153dc24b31eb03ccbbaf3dec217ea8d1c6211179d783c90f  Indicator-OS-v1.0-Mac.zip
dff052669fc42eb583dccbdac77fa1871c96890408f85b74ef038f6be4070950  Indicator-OS-v1.0-Source.zip
9794126f43ae5233507ef65111408099a04592f7ad71bd334b21d33f6bf671e5  Indicator-OS-v1.0-Web-FRESH.zip
f49260ffc60ed19b015874e102b8683fc2be7a000c7a1fb8bda5777429ae83b3  Indicator-OS-v1.0-Web-UPDATE.zip
6fd0ceb28b4654daaeae675fdbde9907c13cd1801cf317e09e3c3f8502f178ac  Indicator-OS-v1.0-Windows.zip
```
