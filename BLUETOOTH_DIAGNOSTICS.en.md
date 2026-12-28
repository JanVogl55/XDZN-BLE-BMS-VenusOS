# Bluetooth and CRC diagnostics

This document summarizes observations from the Humsienk XDZN BLE BMS on Raspberry Pi 4 with Victron Venus OS. The cause of intermittent CRC errors has not been determined.

## Tested environment

- Humsienk XDZN BLE BMS, firmware `HS_12_20004SW10_L141`
- Raspberry Pi 4 Model B Rev 1.5
- Venus OS 3.86
- BlueZ 5.72
- `dbus-serialbattery` 2.1.20260729dev
- Raspberry Pi built-in Bluetooth adapter

## Earlier communication issues

Repeated CRC parsing errors and `failed to parse analog data` messages were recorded. In one earlier sequence, the driver exited after it could not recover the battery, and the connection was subsequently re-established.

## Historical frame checks

| Frame type | Valid CRC | Invalid CRC |
|---|---:|---:|
| DP140 | 5,423 | 0 |
| DP141 | 5,418 | 0 |

These results apply only to the captured historical frames. They do not explain later runtime CRC errors or establish that all frames are error-free.

## Status after V4 deployment (16–28 December 2026)

V4 was deployed on 16 December 2026. On 28 December, the `dbus-serialbattery` process was confirmed running, the installed driver contained scheduled reconnect and recovery logic, and the user confirmed that live data was available in Venus OS. The user had not observed an interruption in live-data availability since V4 was deployed.

The service log was last modified on 19 December. It contained brief `Broken pipe` and DP140 read-timeout errors, followed by `Battery reconnected`. This documents a transient communication error followed by recovery, not a sustained outage. Since the log was not updated after 19 December, it cannot establish whether later warnings occurred.

The result so far is encouraging, but it is not a statistically evaluated long-term stability test.

## Unknowns

- The cause of intermittent CRC mismatches remains unknown.
- Interference, BLE packet loss/corruption, timing, BMS firmware, or another factor have not been distinguished.
- Successful CRC checks of historical captures do not rule out errors under other conditions.
- Raw capture was disabled in the tested configuration (`BMS_CAPTURE_RAW_DATA = False`).

## Security and privacy

No Bluetooth MAC addresses, serial numbers, personal identifiers, or raw captures containing device identifiers are published in this repository.

## Conclusion

The integration can establish a BLE connection and provide live BMS data on the documented setup. Intermittent CRC errors and an earlier driver exit followed by recovery were observed before V4. Since V4 was deployed, the user has not observed an interruption in live-data availability; the 19 December log nevertheless records transient BLE errors followed by successful reconnection. The underlying cause remains unknown.
