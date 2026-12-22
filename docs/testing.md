# Hardware validation

## v1.2 (build c3f27c3)

A clean v1.2 installation was confirmed working on a D1L. The build passed 296 automated checks and both browser images passed simulated flashing. We still need to verify that an upgrade preserves settings on a physical D1L and that the device remains stable over extended use.

| Test | Status |
| --- | --- |
| Clean installation and startup on a D1L | Reported working on one device |
| Slot 0 update from v1.1, preserving identity and settings | Pending hardware confirmation |
| Day and Night changes, persistence and automatic transitions at 22:00 and 07:00 | Pending hardware confirmation |
| Timeout without locking, first tap and wake on RX on and off | Pending hardware confirmation |
| Muted or hidden channels, Quiet Hours, manual Lock and DM privacy | Pending hardware confirmation |
| Wi-Fi, map storage and extended uptime | Pending hardware confirmation |

Try the [30-second check](help.md#try-a-30-second-timeout) and report results using the [hardware test template](https://github.com/MichaelMeshBrad/Indicator-OS/issues/new?template=hardware_test.md). Never include keys, backups or private logs.

## v1.1 (build f9caad7)

The release reports successful software simulation (291 automated tests, 4,123 channel checks and simulated browser flashing). The following are **pending physical verification** unless a tester records a result.

| Test | Status |
| --- | --- |
| Fresh flash on a standard 8 MB D1L | Pending |
| Compatible slot-0 update preserving identity/settings | Pending |
| Cold boot, reboot and build verification | Pending |
| Send, receive, scroll and reply handling | Pending |
| Wi-Fi reconnect after router outage | Pending |
| SD card mapping and history | Pending |
| Recovery from a verified private backup | Pending |
| Extended operation and stability | Pending |

Test only with compatible equipment, suitable radio settings and a verified backup. Record device model, prior version, build, method, expected and observed behaviour and whether the test passed. Do not post keys or backups. Report results via the [issue tracker](https://github.com/MichaelMeshBrad/Indicator-OS/issues).
