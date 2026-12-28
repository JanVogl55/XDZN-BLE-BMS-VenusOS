# XDZN-BLE-BMS-VenusOS

**Practical integration guide and documented experience with the Humsienk XDZN BLE BMS and Victron Venus OS.**

This repository documents a practical integration using the existing `dbus-serialbattery` project. It is not a new standalone BMS driver. Czech documentation: [README.md](README.md).

## Tested hardware and software

| Item | Tested setup |
|---|---|
| Battery | Humsienk LiFePO4, 12 V, 300 Ah, approx. 3850 Wh |
| BMS | XDZN BLE |
| BMS firmware | `HS_12_20004SW10_L141` (also shown as `HS12_20004SW10_L141`) |
| Controller | Raspberry Pi 4 Model B Rev 1.5 |
| Venus OS | 3.86, build `20261202091740` |
| Bluetooth | BlueZ 5.72 |
| Integration | `dbus-serialbattery` v2.1.20260729dev |
| Driver | `bms/xdzn_ble.py` |

These results apply to this specific setup and do not guarantee compatibility with all hardware or software versions.

## Related projects and attribution

- [dbus-serialbattery](https://github.com/mr-manuel/venus-os_dbus-serialbattery)
- [WattCycle BLE protocol research](https://github.com/qume/wattcycle_ble)

The original driver is part of the upstream project. Its header credits `@qume` for BLE protocol reverse engineering and lists WattCycle Mini Smart BMS 314 Ah as tested hardware. This repository documents the additional practical use with a Humsienk 300 Ah battery; it does not claim authorship of the original driver or protocol research.

## Installation and configuration

Follow the current upstream installation guide: https://github.com/mr-manuel/venus-os_dbus-serialbattery

The upstream installer can be downloaded and run with:

```sh
wget -O /tmp/install.sh https://raw.githubusercontent.com/mr-manuel/venus-os_dbus-serialbattery/master/dbus-serialbattery/install.sh
bash /tmp/install.sh
```

The exact installer option used for the original tested setup was not recorded.

Example configuration (replace the placeholder with your own Bluetooth address):

```ini
[DEFAULT]
BLUETOOTH_BMS = Xdzn_Ble <YOUR_BMS_MAC>
BLUETOOTH_USE_USB = False
SERIAL_STARTER_ENABLED = True
GUI_INSTALL_CUSTOMIZATIONS = True
BMS_CAPTURE_RAW_DATA = False
```

For Bluetooth configuration changes, consult the current upstream instructions. The documented service setup command is:

```sh
/data/apps/dbus-serialbattery/enable.sh
```

Some configuration changes, including `BLUETOOTH_BMS` and `BLUETOOTH_USE_USB`, may require a system restart. Follow the current upstream guide.

## Example live data

A D-Bus snapshot from 7 December 2026 showed:

| Parameter | Value |
|---|---:|
| BMS connection | Connected |
| SOC | 100% |
| Battery voltage | 13.48 V |
| Current | approx. 1.8–1.9 A |
| Power | 24.26 W |
| Temperature | 12.1 °C |
| Configured capacity | 300 Ah |
| Capacity reported by BMS | 310.6 Ah |
| Cells | 4 |
| Maximum / minimum cell voltage | 3.373 / 3.368 V |
| Cell voltage difference | 0.005 V |
| Balancing | Off |

This is a single snapshot, not a permanent specification.

## Local driver modifications

Four local differences were identified by comparing the installed driver with its pre-change backup:

1. `self.capacity` default changed from 314.0 to 300.0 Ah.
2. `design_capacity` fallback in `_async_test_connection` changed from 314.0 to 300.0 Ah.
3. `design_capacity` fallback in `_async_get_settings` changed from 314.0 to 300.0 Ah.
4. Remaining capacity is assigned to `self.capacity_remain` instead of `self.remaining_capacity`.

The first three changes set a 300 Ah fallback when the BMS does not provide `design_capacity`. The fourth aligns the attribute with the shared battery class in `dbus-serialbattery`. Details: [CHANGES.en.md](CHANGES.en.md).

## Stability after deploying V4

Local driver version V4 was deployed on 16 December 2026. A review of the installed driver on 28 December confirmed a reconnect-failure counter, scheduled reconnect attempts, recovery handling after communication errors, and a reset of the counter after successful communication.

Since V4 was deployed, the user has not observed an interruption in the availability of live BMS data in Venus OS. On 28 December, the driver process was running and live battery values were available.

The service log contains brief communication errors from 19 December (Broken pipe and a DP140 read timeout), followed by `Battery reconnected`. This shows a transient error followed by recovery; it does not mean that all transient errors have disappeared. The log was last modified on 19 December, so it cannot establish whether later warnings occurred. This is an encouraging operational observation, not a long-term statistical stability test.

## Bluetooth and CRC diagnostics

Repeated CRC parsing errors and `failed to parse analog data` messages were observed. A historical CRC check found valid CRC values in 5,423 DP140 frames and 5,418 DP141 frames, with no invalid CRC in those specific captures. This does not explain the later runtime errors. The cause remains unknown.

See [BLUETOOTH_DIAGNOSTICS.en.md](BLUETOOTH_DIAGNOSTICS.en.md).

## Recovery and backup guide

See [RECOVERY_GUIDE.en.md](RECOVERY_GUIDE.en.md) for the diagnostic checklist, recovery precautions, and dated backup inventory. A supplemental post-V4 configuration backup was created and checksum-verified on 28 December 2026. The archive and extracted copy are stored on a private NAS and Kingston USB drive. The backup also contains the private `config.ini`, so it is not published in this repository. See the recovery guide for its relative locations and verification details.

## GUI, backups, and limitations

GUIv2 registration and QML source files were found on the tested Venus OS 3.86 installation. Their presence does not prove that every page loaded in every UI session.

Back up the system and local integration changes before updates. This repository does not publish system images, personal backup paths, network addresses, Bluetooth MAC addresses, serial numbers, or credentials.

Known limitations:
- The cause of intermittent CRC errors is unknown.
- The exact original installer option was not recorded.
- Results apply to the specific tested setup.
- Live D-Bus values vary.
- This project does not replace official Victron or upstream documentation.

## License

The original documentation text in this repository is licensed under [CC BY 4.0](LICENSE), subject to the exclusions stated there. This license does not apply to third-party source code, the upstream `dbus-serialbattery` project, its driver, or other third-party materials. The upstream project is distributed under GNU AGPLv3; follow its license when reusing or distributing its source code.
