# Recovery guide – Venus OS and Humsienk XDZN BLE BMS integration

**Raspberry Pi 4 • Victron Venus OS 3.86 • dbus-serialbattery • local driver V4**  
Updated: 28 December 2026

This guide is based on the Czech recovery checklist dated 6 December 2026 and the subsequent V4 verification performed on 28 December 2026.

## 1. Important principles

- Diagnose first after an update or failure. Do not automatically reinstall, delete, or overwrite anything.
- Restore only the component proven to be missing or damaged.
- Before overwriting any file, preserve a copy of the current state.
- Never extract an old full backup over a newer Venus OS installation.
- Never restore the overlay-fs `merged` or `work` directories.
- Compare old QML files and overlay templates with the installed Venus OS version before restoring them.
- Writing a full microSD image overwrites the entire target disk. Verify the target device first.
- The complete recovery procedure has not been practically tested. It is a documented plan, not a guarantee of recoverability.

This public guide intentionally omits Bluetooth MAC addresses, serial numbers, private IP addresses, and credentials. Keep private configuration backups only on secure storage.

## 2. Tested setup

| Item | Setup |
|---|---|
| Controller | Raspberry Pi 4 Model B Rev 1.5 |
| System | Victron Venus OS 3.86 |
| BMS | Humsienk XDZN BLE |
| BMS firmware | `HS_12_20004SW10_L141` |
| Integration | `dbus-serialbattery` v2.1.20260729dev |
| Driver | `bms/xdzn_ble.py`, local version V4 |
| Bluetooth | BlueZ 5.72 |
| Application | `/data/apps/dbus-serialbattery` |
| Overlay | `/data/apps/overlay-fs` |

## 3. What was verified after deploying V4

V4 was deployed on 16 December 2026. On 28 December 2026, the following was confirmed:

- the `dbus-serialbattery` process was running,
- the installed driver contained scheduled reconnect and recovery logic,
- live BMS data was available in Venus OS,
- the user had not observed an interruption in live-data availability since V4 was deployed.

The service log contained brief Broken pipe and DP140 read-timeout errors on 19 December, followed by `Battery reconnected`. The log was last modified on 19 December, so later warning frequency cannot be assessed from it. The cause of intermittent BLE/CRC errors remains unknown.

## 4. Previously recorded backup inventory

The following items were listed in an internal checklist dated 6 December 2026. Their current availability and post-V4 contents have not been rechecked.

| Location | Recorded backup | Note |
|---|---|---|
| NAS on Orange Pi | `VenusOS-BMS-doplnkova-zaloha-2026-12-04.tar.gz`, approx. 60 MB | Archive was checked with `tar -tzf` on 6 December; it included startup files, overlay-fs, custom QML files, and dbus-serialbattery |
| NAS – system images | `VenusOS-final.img`, approx. 29 GB | Image represented the system state on 27 November 2026, before V4 |
| NAS – other images | `VenusOS-po-oprave.img` and `VenusOS-pred-opravou.img` | Earlier microSD repair images |
| NAS – driver backup | Two copies of `xdzn_ble.py` from 6 December 2026 | Pre-V4; these are not V4 backups |
| Kingston USB | Two copies of `xdzn_ble.py` from 6 December 2026 | Recorded on the USB drive at that time; current availability not verified |
| Raspberry Pi 4 | Current `/data/apps/dbus-serialbattery/bms/xdzn_ble.py` | File content matching V4 was verified on 28 December |

**Important:** the 6 December driver backups and the 4 December supplemental archive predate V4 deployment on 16 December 2026. They are useful historical restore points but are not substitutes for a current V4 backup. The `VenusOS-final.img` image is older still and restores the entire system to its 27 November state.

## 5. Checks after an update or reboot

Do not overwrite anything before completing the checks.

### A. Check system version

```sh
cat /etc/os-release
```

Also record the Venus OS version shown in its user interface.

### B. Check overlay-fs

```sh
cat /data/apps/overlay-fs/startup.log
mount | grep -E 'OL_|overlay|service-templates|/gui '
cat /data/apps/overlay-fs/overlay-fs.conf
```

Check early startup:

```sh
cat /data/rcS.local
```

The expected configuration starts `/data/apps/overlay-fs/enable.sh` from `/data/rcS.local`. Compare the actual file with the backup; do not add or remove lines blindly.

### C. Check dbus-serialbattery startup

```sh
cat /data/rc.local
tail -n 40 /data/apps/dbus-serialbattery/startup.log
ps | grep -E 'dbus-blebattery|dbus-serialbattery|bluetoothd'
```

The original configuration used this startup command in `/data/rc.local`:

```sh
bash /data/apps/dbus-serialbattery/enable.sh --boot > /data/apps/dbus-serialbattery/startup.log 2>&1 &
```

The actual `/data/rc.local` may contain additional commands. Preserve them.

Note from 28 December 2026: the `sv` command was not available in the shell used. The process was checked with `ps`; do not rely on `sv status` in that environment.

### D. Check the BLE log

```sh
tail -n 40 /var/log/dbus-blebattery.0/current
```

For a shorter list of recent warnings:

```sh
grep -E 'WARNING|ERROR|reconnect|reconnected' /var/log/dbus-blebattery.0/current | tail -n 20
```

Check the log modification time:

```sh
stat -c '%y %s' /var/log/dbus-blebattery.0/current
```

An old log timestamp alone does not prove a connection failure. During the 28 December check, the log still ended with a 19 December entry, while live data was available in Venus OS.

### E. Verify live data

Open the device list and battery page in Venus OS. Check that:

- voltage, current, and SOC are available,
- all four cell voltages are available,
- values continue to change in accordance with the actual battery state.

A running process alone is not sufficient. Availability and updating of live data are decisive.

## 6. Recovery by failure type

Recover only after diagnosis, and preserve the current files before each intervention.

### A. overlay-fs is not active

1. Check for `/data/apps/overlay-fs/enable.sh`, `overlay-fs.conf`, the `upper` directories, and `/data/rcS.local`.
2. Review `startup.log` and active mounts.
3. Compare files with the backup.
4. Do not repeatedly run `enable.sh` without reviewing the log and mounts.

### B. dbus-serialbattery is missing or damaged

1. Check `/data/apps/dbus-serialbattery`, `config.ini`, driver files, and `startup.log`.
2. Preserve the current directory before restoring anything.
3. Compare it with the supplemental archive and separate driver backup.
4. Restore only missing or damaged files.
5. Restore the private `config.ini` carefully; it must contain the correct BMS type and local Bluetooth address. Never publish it.
6. After repair, verify process startup and live data.

**Driver version warning:** the driver copies dated 6 December 2026 are older than V4. To restore V4, use a new backup created from the verified current file after 16 December 2026. Do not replace V4 with an older file merely because its filename contains “working”.

### C. Custom overlay-fs changes are missing

Restore only the relevant files from the archive under:

- `data/apps/overlay-fs/data/gui/upper`
- `data/apps/overlay-fs/data/service-templates/upper`

Do not restore `merged` or `work`. Compare old QML files with the currently installed Venus OS version first.

### D. Startup configuration has changed

Compare `/data/rcS.local` and `/data/rc.local` with the backup. Save current copies before editing and preserve other commands that may have been added by a newer system version or by the user.

### E. The system is seriously damaged

As a last resort, consider restoring a complete microSD image. The `VenusOS-final.img` image in the inventory dates from 27 November 2026 and does not include the later V4 driver. Writing it overwrites the entire target disk and returns the system to an older state.

Write the image only to a correctly identified microSD card, outside the running Raspberry Pi. After restoring it, updates and the newer integration must be applied again using verified backups.

## 7. Supplemental V4 backup – 28 December 2026

After V4 was deployed and operationally checked, a supplemental backup of the current Raspberry Pi 4 configuration was created on 28 December 2026. It includes, in particular:

- the active V4 driver at `dbus-serialbattery/bms/xdzn_ble.py`,
- the private `dbus-serialbattery/config.ini`,
- startup files `rcS.local` and `rc.local`,
- dbus-serialbattery startup and configuration files,
- overlay-fs configuration and custom changes, including relevant `upper` files,
- the `SetupHelper` directory.

The overlay-fs working directories `merged` and `work` are intentionally excluded.

### Backup locations

Two private copies are stored on separate storage locations:

1. **Kingston USB** – in `Zaloha-VenusOS/V4-doplnkova-zaloha-2026-12-28/`.
2. **NAS on Orange Pi** – in `Zaloha-VenusOS/V4-doplnkova-zaloha-2026-12-28/`.

The archive `V4-doplnkova-zaloha-2026-12-28.tar.gz` is also stored on both devices. On the NAS, the archive has additionally been extracted into the directory with the same name.

### Integrity verification

- The archive on Kingston USB and the archive on the NAS have the same SHA-256:
  `936c1176f5cad11a11f5181493af408ea9c1fbfbfbaf36041a02e9b14ffb1508`.
- The archive was tested with `tar -tzf` and was readable.
- After extraction on the NAS, every file was checked with `sha256sum -c SHA256SUMS.txt`; all checks returned `OK`.

The `config.ini` file contains private settings and is stored only on these private storage locations. **It is not included in the public repository.** This public guide does not disclose private network addresses, Bluetooth MAC addresses, or credentials.

This is a verified supplemental backup of the post-V4 configuration. It is not a new full microSD image, and a complete system recovery from this backup set has not been practically tested.

## 8. Recovery record

For each update or recovery, record the date, Venus OS version, driver version, actions performed, and live-data verification result.

---

**Document status:** updated 28 December 2026. V4 has been operationally checked by confirming the running process and live data. Full system recovery and restoration from individual backups have not been practically tested.
