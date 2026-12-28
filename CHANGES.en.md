# Local changes to the XDZN BLE driver

This document describes differences identified by comparing the local `bms/xdzn_ble.py` with the `xdzn_ble.py.pred_zmenou` backup from 28 November 2026. This is not a new driver; it is based on [dbus-serialbattery](https://github.com/mr-manuel/venus-os_dbus-serialbattery).

## Four identified local differences

| Area | Original | Local change |
|---|---|---|
| Constructor, `self.capacity` | `314.0` | `300.0` |
| `_async_test_connection` fallback `design_capacity` | `314.0` | `300.0` |
| `_async_get_settings` fallback `design_capacity` | `314.0` | `300.0` |
| `_async_refresh_data` | `self.remaining_capacity` | `self.capacity_remain` |

The first three changes set a 300 Ah fallback matching the nominal Humsienk battery capacity when the BMS does not provide `design_capacity`. They do not force the measured capacity to 300 Ah. In a 7 December 2026 snapshot, configured capacity was 300 Ah while `/Capacity` was 310.6 Ah.

The fourth change aligns the remaining-capacity assignment with the `capacity_remain` attribute used by the shared battery class in `dbus-serialbattery`.

## V4 – BLE communication recovery (deployed 16 December 2026)

V4 added more robust BLE reconnection handling. A review of the installed driver on 28 December confirmed:

- reconnect-failure counter: `_reconnect_failures`,
- scheduled reconnect through `_schedule_reconnect()`,
- reconnect handling after communication errors,
- reset of the failure counter after successful communication.

V4 extends the four local changes above; it does not replace the upstream project or create a standalone driver.

### Operational result so far

Since V4 was deployed, the user has not observed an interruption in live-data availability in Venus OS. On 28 December the driver process was running and live data was available.

The log records brief BLE errors on 19 December (Broken pipe and DP140 timeout), followed by `Battery reconnected`. Communication recovered in that recorded case, but it would be inaccurate to claim that no transient errors occurred. The log was last modified on 19 December, so later warning frequency cannot be assessed from it. This is an ongoing observation, not a long-term stability test.

## Verification and attribution

The four original differences were identified by direct comparison with the pre-change backup. This repository does not include the full driver. Follow the upstream GNU AGPLv3 license when reusing or distributing its source. The upstream driver header credits `@qume` for BLE protocol reverse engineering and originally lists WattCycle Mini Smart BMS 314 Ah as tested hardware. The documented setup uses Humsienk 300 Ah.
