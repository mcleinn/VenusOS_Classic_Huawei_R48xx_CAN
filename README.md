# Huawei R48xx rectifiers as DVCC-managed chargers on Venus OS (tested with a Cerbo GX)

A CAN driver and a small DVCC extension that let Huawei R4875 (R48xx family) telecom rectifiers
charge a Victron ESS battery under the control of a Victron GX device. The battery's BMS limits, the
user's charge-current limit and the ESS state decide how much current the rectifiers may deliver;
the driver turns that into on-line setpoints on the Huawei CAN bus, keeps the units alive and
stops them when anything goes stale. The chargers appear as `com.victronenergy.charger` services
in the Device List, the Remote Console and VRM.

Tested with a Cerbo GX. The driver uses only SocketCAN, D-Bus and the services every Venus OS
device has, so other GX devices with a VE.Can port (Venus GX, Ekrano GX, a Raspberry Pi with a CAN
hat) should run it too; expect to adapt the interface name and the service `run` script, and
re-check the DVCC extension against your `dbus-systemcalc-py` version.

What you need for the core setup: a GX device, one or two rectifiers wired to its VE.Can port, a
battery with DVCC in force. Nothing else. The two optional add-ons at the end (a repeater for the
rectifiers' control boards and an overview tile) are for installations that have those parts.

Built for and tested on one installation; everything here is tied to the Venus OS version and the
hardware listed below. Read the status section before relying on it.

## Tested with

| Component | Exact device / version |
| --- | --- |
| GX device | Victron Cerbo GX (original revision, SoC CAN controller `1c2bc00.can` on the VE.Can port); since 2026-12-04 a Cerbo GX MK3 (SoC CAN controller `20701000.can`, interface `vecan0`) |
| Venus OS | **v2.92** (`dbus-systemcalc-py` **2.103-1**, Cerbo GX) and **v3.85** (**2.257-1**, Raspberry Pi and Cerbo GX MK3); the DVCC extension exists for exactly these two versions, one hash-pinned installer each under `src/patch/` |
| Rectifier 1 | Huawei **R4875G5**, 69 A nominal (output voltage read from register 0x85) |
| Rectifier 2 | Huawei **R4875G1**, 75 A nominal (output voltage in 0x75, on-line limit echoed in 0x76) |
| Rectifier 3 | Huawei **DMA-48-75**, 75 A nominal (current scale `ratio1024`, confirmed at 20 A and 50 A on the battery, 2026-12-24) |
| Battery | Pylontech lithium bank with its CAN BMS on the Cerbo's BMS-Can port (DVCC on, BMS charge limits in force) |
| Inverter/charger | Victron Quattro in an ESS; the rectifiers' DC output goes straight to the battery bus |
| AC source for the rectifiers | Hyundai HY8500LEK petrol generator, 8 kW, through a 16 A RCBO (2.6 kW drawn at 50 A) |
| Huawei bus | Both rectifiers on the Cerbo's VE.Can port (its two RJ45 sockets are one interface, `can0`), 125 kbit/s, 29-bit identifiers, 120 Ω terminators at the rectifier ends, nothing at the Cerbo |
| Development machine | Windows 11, Python 3.12 for the test suites; the Cerbo runs Python 3.8 without `python-can` |
| Optional add-on hardware | The ESP32-based control/display boards fitted to the two rectifiers, fed through a CANable 2.5 two-channel USB CAN adapter (`gs_usb`, `can2`/`can3`). Not needed for the driver |

The project folder is still named `R4850G2`, the model assumed before the e-labels were read. The
protocol is the same family; every register and scale the driver relies on was measured on the two
units above. Other R48xx models should work with the `conservative` current scale until a load test
confirms theirs.

## Platforms (2026-11-19)

The driver runs on two firmwares from the same code; only the interface selection and the deploy scripts differ.

| | Cerbo GX | Raspberry Pi 5 (stand-in) |
| --- | --- | --- |
| Venus OS / Python | v2.92 / 3.8 | v3.85 / 3.12 |
| Rectifier bus | VE.Can port, `can0` (SoC controller `1c2bc00.can`) | channel 2 of a gs_usb CAN adapter (CANable 2.5), `gs_usb:1` |
| `driver.json` | from `src/deploy/driver.example.json` (`interface` unset = `can0`) | from `src/deploy/driver.example.json` with `"interface": "gs_usb:1"` |
| Service script | `src/deploy/service/run` (or `run-core`) | `src/deploy/service/run-pi` |
| DVCC extension (control) | `src/patch/2.103-1/`, installed 2026-10-22 | `src/patch/2.257-1/`, installed 2026-11-23 (port record `docs/DVCC_Port_Venus_3.85_Assessment.md`) |
| Venus CAN profile of that port | Disabled (0) | Disabled (0) |

`--interface` (or `"interface"` in the config) is either a kernel name or `<driver>:<dev_id>`. `gs_usb:1` selects the
gs_usb channel whose kernel `dev_id` is 1 (sysfs `/sys/class/net/canX/dev_id`), so the driver follows the hardware
when `can0`/`can1` are numbered differently after a reboot or a re-plug; it refuses to start when no interface or
more than one matches, and, as always, when the Venus profile of the resolved interface is not Disabled. On the Pi
channel 1 (`dev_id` 0) carries the Pylontech BMS link and is never touched. The link manager also clears a leftover
`listen-only` flag (found 2026-11-19: after a passive capture the link was "up" at 125 kbit/s, nothing was
acknowledged and a unit repeated one frame 780 times a second).

`boot.sh` runs the DVCC and GUI-tile guards only where those installers exist. Control is requested only while
`/data/huawei/control-enabled` exists, on either platform; without the DVCC extension of the device's systemcalc version
the marker has no effect (no budget, driver stays inhibited).

## Platform: Cerbo GX MK3 (2026-12-04)

Same code as on the Pi, Venus OS v3.85 and DVCC extension `src/patch/2.257-1/`. The rectifiers are on the built-in
VE.Can port, which this device names `vecan0` (SoC controller `20701000.can`); the Pylontech BMS is on the BMS-Can
port (`vecan1`) and is never touched. `driver.json` has `"interface": "vecan0"`, the service script is
`src/deploy/service/run-mk3` (installed as `/data/huawei/service/run`); it passes `--device 20701000.can`, so the
driver refuses to start on any other controller. No USB CAN adapter and no display repeater on this device.

## Status (2026-12-25)

Verified on hardware since the list below was written:

- Two units charging together through the driver on the Cerbo GX MK3 (R4875G1 and DMA-48-75, 2026-12-25, both on
  one petrol generator): 30, 40 and 50 A per unit, each unit within 0.2 A of its limit, limits changed while
  charging. At 2 x 50 A (5.3 kW AC) the generator ran at 47.7 Hz and stumbled once (44.7 Hz, 203 V for a few
  seconds) without either unit dropping out; 2 x 40 A (4.2 kW) ran steadily at 48.8 Hz and 228 V.
- With the generator badly set up (choke not fully open) the AC input swung between 115 and 229 V; both units
  dropped to 0 A and ramped up again by themselves many times, no fault, no driver restart.
- The DMA-48-75 delivers 50 A (2.6 kW AC). It was capped at about 8 A before, because its fan ran at low
  speed and the module limits itself to the power it has cooling for. With the fan at full speed the cap was
  gone. The same was seen on the R4875G1 on 2026-11-03, where the power-available ratio in 0x77 rose from
  0.10 to 0.86. A unit that stays far below its limit without a fault: read 0x77 and check the fan.
- AC presence from the AC input voltage register 0x78 is built (driver 0.9.2); it is covered by the test suite
  and has not been checked separately on hardware.

## Status (2026-11-05)

Verified on hardware:

- The R4875G1 charges the bank at the full 50 A per-unit limit through the driver under the patched
  DVCC: setpoints acknowledged in 4 to 34 ms, current confirmed by a clamp meter (2026-11-03) and by
  the Pylontech BMS current (2026-11-04), 0 to 50 A ramp at 5 A/s with 1 V of generator sag at most.
- The R4875G5: identification, telemetry, voltage control, acknowledgements and the persistent
  zero-current default with its fallback, verified on the bench and from the Cerbo.
- Persistent default of 0 A on both units, so a unit that loses its controller stops charging within
  about 75 s (measured) instead of charging on with a stale limit.
- Operator switch (`/Mode`), per-unit limit, DVCC heartbeat loss, charger AC off and on while the
  driver runs, driver restart, Cerbo reboot in telemetry mode.
- 125 driver tests on a simulated bus (153 as of 2026-12-25) and 33 DVCC-extension tests in Victron's own test harness.

Not yet verified on hardware:

- A unit that loses its AC while its DC side stays on the bank keeps its CAN alive and is still
  reported as available to the DVCC. Harmless with one unit, with two it would hold half the budget.
  The fix (AC presence from the AC input voltage register 0x78) was built later, see the status above.
- A cold start of a unit while the driver runs, a Cerbo reboot in control mode, the fallback test under
  load. (Two units charging together: verified 2026-12-25, see above.)

## How it works

```
                 BMS limits, ESS state, user limit
                            |
   dbus-systemcalc-py  +----v---------------------+   /Link/ChargeCurrent, /Huawei/Heartbeat
   (patched DVCC)      | managedcharger.py budget |-----------------------------------------+
                       +--------------------------+                                         |
                                                                                            v
   /data/huawei         +-----------+   +-----------+   +--------------+   +----------------------+
   one process, one bus | canbus.py |<->| engine.py |<->| modules.py   |<->| dbus_services.py     |
                        | SocketCAN |   | poll/tick |   | per serial   |   | charger + dcsource   |
                        +-----+-----+   +-----+-----+   +--------------+   +----------------------+
                              |               |  control.py: DVCC watchdog, governor, commander
                        can0 125 kbit/s       |
                              |               |
                   +----------+----------+    |
                   | R4875G5  | R4875G1  |    |
                   +---------------------+    |
```

**Driver** (`src/driver/huawei/`): raw SocketCAN without `python-can`, a codec for the Huawei R48xx
protocol, one `Module` per serial with requested, sent, acknowledged and measured values kept apart,
a governor that clamps every request (DVCC budget, per-unit limit, 1.22 × nominal, BMS charge
voltage, ramp 5 A/s) and refuses with a reason, a commander that only writes to units that answered
a status poll and carry a zero stored default, keep-alive resend every 5 s, zero as the last frame on
exit, fail-safe exit on any exception. Addresses are relearned from the bus, identity is the serial.
Publishes one `com.victronenergy.charger.huawei_<serial>` service per unit plus an optional
`dcsource` mirror that VRM draws. Supervised by daemontools from `/data`, survives firmware updates.

**DVCC extension** (`src/patch/`): a version-pinned, whole-file replacement of `delegates/dvcc.py`
(14 hunks) and a new `delegates/managedcharger.py`. It splits a budget (BMS charge current limit,
user limit, solar, optional SOC ceiling) between the Huawei chargers and the Multi, writes
`/Link/ChargeCurrent` and a heartbeat counter to each charger every 3 s, counts chargers with
`/State != 0` as active and writes an explicit 0 to the rest. Installer with hash pinning, rollback
and a boot-time guard.

**Operator tools** (`src/deploy/`): `huawei-status.py` (one column per unit, read from D-Bus) and
`huawei-ramp.py` (operator-paced load tests and commissioning beside the running driver).

The design and the measured facts it rests on are written up in the documents listed at the end.

## Repository layout

| Path | Content |
| --- | --- |
| `src/driver/huawei/` | The driver package (`canbus`, `protocol`, `modules`, `control`, `engine`, `dbus_services`, `main`; `display` is the optional repeater) |
| `src/driver/tests/` | 153 tests with a synchronous PSU simulator and a control-board simulator on an in-process bus |
| `src/driver/README.md` | Dated engineering notes: what each unit taught the driver, every build since 0.7 |
| `src/deploy/` | What goes to `/data/huawei` on the Cerbo: service scripts, `boot.sh`, `driver.example.json`, the operator tools; plus the test installation's `run` and `huawei-usbcan.conf` (with the optional boards); the installation's own `driver.json` files are git-ignored |
| `src/patch/` | DVCC extension, one folder per `dbus-systemcalc-py` version (`2.103-1/` for Venus v2.92, `2.257-1/` for v3.85): `managedcharger.py`, `patched-dvcc.py`, the unified diff, `apply_hunks.py` (source of the hunks), `install.sh`, the pristine upstream tree with its tests (MIT); shared tests in `tests/` (`src/patch/README.md`) |
| `src/classic-gui/` | Optional overview tile: modified QML, diffs, the files as found on the device, installer |
| `docs/Design_Option1_DVCC_Patch.md` | Design and implementation record of the DVCC extension |

The dated evidence files, bench logs, CAN captures and project notes behind the status section are
kept outside the repository.

## Modifications to the rectifier

What had to be done to the modules themselves on the test installation, in the order it matters. Details and
pin numbers are in "Before you start" below.

| # | Modification | Why | Without it |
| --- | --- | --- | --- |
| 1 | Tie both slot-detect pins to OUTPUT- | A bare module keeps its output stage off outside a Huawei shelf | 0 A, every CAN command acknowledged, status bit 9 (standby) |
| 2 | R4875G1 only: bridge pins 9 and 10 | Lifts the module's own limit to the full 75 A | Module reports a 52 A rating and stops at 53 A |
| 3 | CAN-H, CAN-L and GND from the edge connector to the GX device, 120 Ω terminator at the rectifier | The only control path | No communication. A cable left plugged into the GX device with no unit and no terminator at its end stopped the whole bus |
| 4 | Thick DC output cables soldered to the output plate, with a battery connector (QS8 here) | 50 to 75 A continuous | A solder joint of one output cable was open on one unit: it reported its set voltage and delivered 0 A, with no fault. Check continuity from the connector pin to both sides of each joint |
| 5 | Fan at full speed: disconnect the fan's PWM wire (yellow on the fitted 4-wire fan), keep the tacho wire (blue) | Outside a shelf the fan stayed at low speed and the module limits itself to the power it has cooling for | About 8 A instead of 50 A, no fault; 0x77 reads about 0.10. Without the tacho signal the module derates as well |
| 6 | Optional: retrofitted heatsinks inside the module | Lower internal temperature | At 40 A the unit with heatsinks ran at 46 °C, the one without at 57 °C (both fans at full speed) |
| 7 | AC inlet and cord sized for 16 A continuous | A unit draws 2.6 kW at 50 A, 12 to 14 A depending on the supply voltage | A C13 cord burned through near its wall plug after 10 minutes at 13.9 A. The unit's own AC voltage reading showed it beforehand: 9 V below the supply |
| 8 | Optional: a status display per unit. Hardware: Waveshare ESP32-S3-Touch-AMOLED-1.64. Firmware: `charger-display/` in this repository | Shows the unit's current, voltage, power and state at the charger and has a pause button for that unit. It reads the driver's values from the GX device over Wi-Fi (MQTT), so it needs no connection to the module other than power | Nothing is lost for charging: the driver and the Device List / VRM work without it |

Not hardware, but needed once per module before it charges: a stored default of 0 A (register 0x04) and a stored AC
input limit that matches the supply (register 0x09), see step 5.

## Installation (core: driver and DVCC extension)

The steps below are what was done on the test installation, in order. Everything lives under
`/data/huawei` on the GX device, which firmware updates leave alone. You need root SSH access to
it. **Nothing below enables charging**; that is step 6 and stays off until you turn it on.

### 0. Before you start

- Venus OS v2.92 (`dbus-systemcalc-py` 2.103-1) or v3.85 (2.257-1); `opkg list-installed dbus-systemcalc-py`
  tells which. Use the matching folder under `src/patch/` throughout: its installer checks the SHA-256 of
  `delegates/dvcc.py` and refuses any other version. For another version port the hunks in that folder's
  `apply_hunks.py` first (`src/patch/README.md`).
- Wire the rectifiers to the VE.Can port (RJ45 pin 7 CAN-H, pin 8 CAN-L, pin 3 GND; on the Huawei
  edge connector the top/white pin was CAN-L and the bottom/black pin CAN-H on the tested units).
  Terminate at the rectifier ends, not at the Cerbo. Verify the pinout on your units first.
- **Enable pins.** A bare module keeps its output stage off, whatever CAN says, until its two slot-detect
  pins are tied to OUTPUT- (R4850G2 teardown: "connect both the slot detect 1 and slot detect 2 pins to
  OUTPUT-"; R4875G1 community pad-jump: pins 11 and 12 to DC-, i.e. to pins 1/2). With the pins open the
  module reports status bit 9 (standby) and acknowledges every set frame without ever energising the
  output; the standby register 0x32 does not override the pin. On the R4875G1 a further bridge of pins
  9 and 10 lifts the module's own limit from 53 A to its full 75 A; without it the module reports a
  52 A rating over CAN (info 0x0001 and 0x88). The add-on boards of the two original units do this
  wiring; a replacement module without such a board needs it done by hand (found 2026-11-19 on the
  DMA-48-75, see `src/deploy/bench-noload.py`). Pin numbers come from community sources, not from a
  Huawei document: check against your module's label/manual before bridging anything.
- Settings → Services → VE.Can port → **Disabled**. The driver refuses to start while a Victron
  process owns `can0` and configures the link itself (125 kbit/s, `restart-ms 100`).
- Each rectifier must hold a **persistent default of 0 A** (register 0x04). The driver never writes
  to a unit whose first status burst reports a non-zero stored default (`/Huawei/DefaultLimitOk` = 0).
  The commissioning command is in step 5.
- Each rectifier must also hold an **active AC input current limit** (register 0x09, non-volatile) that
  matches its supply, 16 A here (one 16 A RCBO per unit). The limit is a hard ceiling on what the unit
  draws from the mains and a unit whose stored limit is 0 A keeps its output off (bench 2026-11-03).
  Factory-fresh units may ship with 0; the write is part of commissioning a new unit (step 5). R4875 family only: the register is not supported on the R4850G2 (patagonaa).
- Keep a backup of the Cerbo's `/data` and note the installed version of `dbus-systemcalc-py`.

### 1. Copy the files

From the repository root on your PC (replace `cerbo` with your GX device's host or SSH alias):

```sh
ssh root@cerbo 'mkdir -p /data/huawei/src /data/huawei/log /data/huawei/patch /data/huawei/service/log'
scp -r src/driver root@cerbo:/data/huawei/src/
scp src/deploy/service/run-core root@cerbo:/data/huawei/service/run
scp src/deploy/service/log/run   root@cerbo:/data/huawei/service/log/run
scp src/deploy/driver.example.json root@cerbo:/data/huawei/driver.json
scp src/deploy/boot.sh src/deploy/huawei-status.py src/deploy/huawei-settings.py src/deploy/huawei-ramp.py src/deploy/ramp-remote.sh src/deploy/bench-noload.py root@cerbo:/data/huawei/
V=2.103-1   # your dbus-systemcalc-py version: 2.103-1 on Venus v2.92, 2.257-1 on v3.85
scp src/patch/$V/install.sh src/patch/$V/patched-dvcc.py src/patch/$V/managedcharger.py root@cerbo:/data/huawei/patch/
ssh root@cerbo 'chmod +x /data/huawei/boot.sh /data/huawei/service/run /data/huawei/service/log/run \
    /data/huawei/patch/install.sh /data/huawei/ramp-remote.sh'
```

`run-core` starts the driver on `can0` with nothing else. (The test installation runs the shipped
`run`, which additionally gates the USB adapter of the optional control boards; see the add-ons.)

### 2. Describe your units in `/data/huawei/driver.json`

Edit the copied template: replace the two placeholder serials (12 hex digits, printed by
`huawei-status.py` once the driver runs, or read from the unit's e-label).

- `scales`: current-scale policy per serial. `ratio1024` (raw = A / nominal × 1024) is confirmed by
  clamp meter on both tested models. Use `conservative` for an unknown model until a load test
  confirms the scale.
- `names`: the `/CustomName` shown in the Device List and VRM.
- `excluded`: serials that are polled and shown but never written to; empty for normal use.
- `output_enable`: leave `"none"`. On the tested models the first non-zero current limit switches
  the output stage on; the standby register does not.
- `display`: only with the optional control-board repeater (add-on A).

With one rectifier, change `--expected 2` to `1` in `/data/huawei/service/run`.

### 3. Install the DVCC extension

```sh
/data/huawei/patch/install.sh check      # must say: state: pristine
/data/huawei/patch/install.sh install    # backs up, replaces dvcc.py, adds managedcharger.py, restarts systemcalc, verifies
dbus -y com.victronenergy.system /Control/ChargerChargeCurrent GetValue   # 1 = extension running
```

`install.sh rollback` restores the pristine file. The boot guard (step 4) re-applies the extension
after a firmware update only if the new root file system carries the identical pristine file of its version;
anything else leaves `/data/huawei/dvcc_unsupported` behind and the driver keeps `/State` 0, so
nothing charges on an unknown DVCC.

New settings on `com.victronenergy.settings`: `/Settings/Dvcc/ChargerMaxSoc` and
`/Settings/Dvcc/ChargerResumeSoc` (optional SOC ceiling for the Huawei budget; 100/98 on the test
installation means no ceiling, the BMS charge limit ends the charge), `/Settings/Dvcc/ChargerPriority`
(0 = Huaweis before the Multi, 1 = Multi first) and `/Settings/Dvcc/ChargerCompensateVebus` (1 = the Huawei
budget may also cover what the Multi is inverting; default 0). A fresh installation starts with the defaults
90 / 85 / 0 / 0. After `install`, restart the driver once (`svc -t /service/huawei-charger`) so it picks up
`/Control/ChargerChargeCurrent`.

### 4. Autostart

`boot.sh` runs the DVCC guard, links `/data/huawei/service` into `/service` so daemontools
supervises the driver (restart on crash; `svc -d|-u|-t /service/huawei-charger` for stop, start,
restart) and, only if `/data/huawei/huawei-usbcan.conf` exists (add-on A), installs that modprobe
file. Append it to `/data/rc.local` (create the file with `#!/bin/sh` and `chmod +x` if it does not
exist) and run it once:

```sh
echo '/data/huawei/boot.sh' >> /data/rc.local
/data/huawei/boot.sh
svstat /service/huawei-charger /service/huawei-charger/log
```

Logs go to `/data/huawei/log` (`tail -f /data/huawei/log/current | tai64nlocal`).

### 5. First run: telemetry only

Without the marker file of step 6 the driver polls, identifies and publishes the units but sends no
setpoint, whatever the DVCC asks. Watch:

```sh
python3 /data/huawei/huawei-status.py --watch 5
```

Each unit should show its serial, model, firmware, address, `DefaultLimitOk 1`, voltage, current and
temperatures, and appear in the Device List as "Huawei 1" / "Huawei 2". A unit with
`DefaultLimitOk 0` needs commissioning: with its DC side disconnected (open output, below 40 V) run
`python3 /data/huawei/huawei-ramp.py --standalone <serial>`, enter `defaults 52.4 0 persist`, then
let the unit fall back (driver stopped for about 100 s) and check that the readback is 0.

**Every new unit, before its output is connected:** store the AC input current limit and run the no-load
check in one go (`src/deploy/bench-noload.py`, copied to `/data/huawei/`; the bus is `can0` on a Cerbo, the
Huawei channel of the USB adapter on the Pi):

```sh
python3 /data/huawei/bench-noload.py --interface can0 --addr <addr> --volts 50 --amps 5 --hold 60 --ac-limit 16
```

It writes 0x09 = 16 A active (acknowledged, persists), then an on-line voltage and current limit every
5 s and prints acks, the 0x76 readback, the open-output voltage, status bits, fan status (0x87) and the
power-available ratio (0x77); it ends with 0 A. Expected on the R4875G1/G5: the output stage switches
on with the first non-zero limit and the open terminals show the set voltage. The DMA-48-75 unit
commissioned 2026-11-19 acknowledged everything but kept its output stage off without a DC bus
(standby flag set throughout), so for that model the open-output check is skipped and the first
on-line test is done on the battery. This step was missing from the setup before 2026-11-19; the two
original units received their 16 A during the load tests of 2026-11-03.

### 6. Enable control

Four Venus **settings** decide whether anything charges, and a fresh installation has them at the
safe defaults: the SOC ceiling for the managed chargers (90 / 85 %), the charger priority, each
unit's current limit (0 A) and each unit's operator switch (off). They are persisted on
`com.victronenergy.settings`, so they are not part of the files copied in step 1. Put the values
you want into the `settings` block of `/data/huawei/driver.json` (see `driver.example.json`: SOC
ceiling 100 / 98 = none, the BMS limit ends the charge; `charger_priority` 0 = Huaweis before the
Multi, 1 = Multi first; `charge_current_limit` per serial; `mode_on` = serials to switch on) and
apply them with the script, once the driver has shown the units (step 5):

```sh
python3 /data/huawei/huawei-settings.py --check   # current vs wanted, changes nothing
python3 /data/huawei/huawei-settings.py           # applies; idempotent, re-run any time
touch /data/huawei/control-enabled
svc -t /service/huawei-charger
```

The same by hand (`%` makes the Venus `dbus` tool send a number instead of a string; the operator
switch is also on the charger's page in the Device List):

```sh
dbus -y com.victronenergy.settings /Settings/Dvcc/ChargerMaxSoc SetValue %100
dbus -y com.victronenergy.settings /Settings/Dvcc/ChargerResumeSoc SetValue %98
dbus -y com.victronenergy.charger.huawei_<serial> /Settings/ChargeCurrentLimit SetValue %50
dbus -y com.victronenergy.charger.huawei_<serial> /Mode SetValue %1
```

Why this is a step of its own (2026-11-23, Raspberry Pi): with the DVCC extension installed and
the control marker present, the unit was budgeted and the overview tile appeared, but the unit
delivered 0 A because its limit was still at the default 0, and before that the SOC ceiling at its
default 90 % had given it no budget at 97 % SOC. Everything else was correct.

Within about 10 s the unit shows `/State` 252, receives its share of the budget on
`/Link/ChargeCurrent` and ramps at 5 A/s. `rm /data/huawei/control-enabled; svc -t
/service/huawei-charger` returns to telemetry only; `/Mode` 4 switches a unit off at once (zero
written within a tick). Both settings persist across restarts and reboots.

Do the first run as a load test rather than in production: `huawei-ramp.py` steps one unit through
20/40/50 A beside the driver, never above what the driver itself would allow at that moment, and
stops to 0 A on any anomaly.

## Optional add-ons

### A. Repeater for the rectifiers' control boards (`huawei/display.py`)

Only for rectifiers fitted with the add-on ESP32 control/display boards. Those boards are CAN
masters: left on the module bus they rewrite the defaults every 0.62 s and fight the driver, so the
test installation cuts them from the bus and feeds each board from the driver through its own USB
CAN channel. The repeater forwards each unit's frames to its board with the address rewritten,
answers the board's writes with the protocol acknowledgement and never holds the module link. A
plain rectifier without such a board needs none of this.

Hardware: a `gs_usb` adapter (CANable 2.5 two-channel on the test installation). Because the Cerbo
names CAN interfaces by probe order, the adapter must never take `can0`/`can1` from the built-in
ports: `src/deploy/huawei-usbcan.conf` blacklists `gs_usb` and the shipped `src/deploy/service/run`
loads it only after the built-in ports are in place, so the channels land on `can2`/`can3`. Their
Venus profiles must be Disabled.

```sh
scp src/deploy/service/run root@cerbo:/data/huawei/service/run     # replaces run-core
scp src/deploy/huawei-usbcan.conf root@cerbo:/data/huawei/
# add the "display" block to /data/huawei/driver.json (see src/driver/README.md), then
ssh root@cerbo '/data/huawei/boot.sh; svc -t /service/huawei-charger'
```

Details and the measurements behind it: `src/driver/README.md`.

### B. Overview tile on the classic GUI (`src/classic-gui/`)

A purple "AC Charger" box on the overview page of the classic GUI (Venus OS v2.x) while a Huawei
charger is active (`/Dvcc/Chargers/Active` > 0). The installer is hash-pinned to the test
installation's files (a pristine `HubData.qml` and an already-modified `OverviewHub.qml`), so on
another device it reports `unknown` or `pristine` and refuses. Apply the portable form instead,
`src/classic-gui/diffs/huawei-tile-all.diff`, to `/opt/victronenergy/gui/qml/`, then
`svc -t /service/gui`. The GUI lives in `/opt`, so re-apply after a firmware update. The driver and
the DVCC extension do not need it; without it the chargers still show in the Device List and VRM. On Venus
v3.85 (Raspberry Pi) the same two-file change is part of that device's classic-GUI modifications
(`/data/gui-mods/`, ported 2026-11-18); it binds the same `/Dvcc/Chargers/*` paths, so it needs the 2.257-1
extension to show anything. VRM itself lists the chargers in the Device List and the Advanced widgets; its
production dashboard has no box for AC chargers of any make.

## Operation

| What | Where |
| --- | --- |
| Per-unit status, one column per charger | `python3 /data/huawei/huawei-status.py` (`--watch 5`, `--json`) |
| Driver log | `/data/huawei/log/current` (multilog, rotated) |
| Stop / start / restart the driver | `svc -d`, `svc -u`, `svc -t /service/huawei-charger` |
| Budget and allocation | `com.victronenergy.system /Dvcc/Chargers/Budget`, `/Count`, `/Active`, `/<n>/Power`; `/Control/ChargerChargeCurrent` |
| Per-charger service | `com.victronenergy.charger.huawei_<serial>`: `/State` (252 = under DVCC control, 0 = must not deliver), `/Dc/0/*`, `/Ac/In/L1/*`, `/Link/*`, `/Mode`, `/Settings/ChargeCurrentLimit`, `/Alarms/*`, `/Huawei/*` (limiting reason, sent/acked/measured limit, output on, default verdict, heartbeat, command age) |
| Why a unit is not charging | `/Huawei/LimitingReason` on its service, in plain words |
| Temporary pause from a display | write a non-zero, changing value to `/Huawei/PauseRequest` (MQTT `W/<portal>/charger/<instance>/Huawei/PauseRequest`): the unit is held at 0 A for 90 s per request, `/Huawei/Paused` shows it; 0 releases. Not persisted: a display that stops re-sending lets it lapse (the charger-display's pause page does this) |
| Return to a stock Cerbo | `svc -d /service/huawei-charger`, remove the `boot.sh` line from `/data/rc.local`, `install.sh rollback`, GUI rollback if installed, VE.Can profile back as it was |

## Safety rules the code follows

- Missing or stale data never means unlimited charging. No DVCC heartbeat for 10 s, no budget,
  no acknowledgement within 1 s, a measured current above the limit, an uncommanded output or any
  exception in the main loop ends in a 0 A write and `/State` 0.
- A unit is written to only after it answered a status poll in this process, carries a zero stored
  default and is not excluded; the last frame on exit is always 0 A.
- Setpoints are clamped to the DVCC budget, the per-unit limit, 1.22 × nominal and the BMS charge
  voltage, and rise at 5 A/s.
- The Cerbo's own ESS logic is never touched: no change to the ESS mode, the minimum SOC or the
  battery's limits.

## Development and tests

```sh
cd src/driver && python -m pytest tests -q        # 153 tests, simulated units and boards, no CAN hardware
python src/patch/tests/run_tests.py               # 33 tests inside Victron's dbus-systemcalc-py harness
```

The driver tests run on Windows, Linux and the Cerbo (`python3 -m unittest discover -s tests -p
"test_*.py"`). The DVCC tests assemble a throw-away copy of the pinned upstream tree; on Windows the
stand-ins in `src/patch/tests/win-shim/` satisfy the `dbus`, `gi` and `fcntl` imports.

Deploying a driver change: copy the changed files under `/data/huawei/src/driver/huawei/`, bump
`VERSION` in `huawei/__init__.py`, `svc -t /service/huawei-charger`, and watch the log for
"inhibited -> ready". Deploying a DVCC change: update the hashes in `install.sh`, copy the three
files to `/data/huawei/patch/`, `install.sh install`.

## Documents

- `docs/Design_Option1_DVCC_Patch.md`: design and implementation record of the DVCC extension,
  including the D-Bus facts of Venus OS v2.92 it rests on.
- `src/driver/README.md`: the driver's engineering notes, what each unit taught it, build by build.
- `src/classic-gui/README.md`: the optional overview tile.

## Acknowledgements

- Protocol groundwork: [craigpeacock/Huawei_R4850G2_CAN](https://github.com/craigpeacock/Huawei_R4850G2_CAN)
  and [patagonaa/huawei-r48xx](https://github.com/patagonaa/huawei-r48xx).
- [victronenergy/dbus-systemcalc-py](https://github.com/victronenergy/dbus-systemcalc-py) (MIT), whose
  2.103-1 tree is kept pristine under `src/patch/upstream-2.103-1/` as the patch base and test harness.

## License

No licence has been chosen for this project's own files yet. The Victron code under
`src/patch/upstream-2.103-1/` keeps its MIT licence.
