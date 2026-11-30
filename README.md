# SunSprout firmware

ESPHome configuration for the SunSprout hub. The board itself (schematic, PCB, docs) is in
[SunSprout](https://github.com/JohnNeville/SunSprout); this repository moved out of it so that
firmware changes do not add commits to the hardware history.

## Layout

| Folder | What is in it |
|---|---|
| `modules/` | Packages you include from a device file. Each does one job and has no name, networking or credentials of its own. |
| `devices/` | Complete images, built by CI and attached to every release. Flash these, or pull one in as a package from your own device file. |
| `examples/` | Device files to copy and change: a complete device with your own WiFi and secrets. |

### Modules

| File | What it is |
|---|---|
| `modules/hub.yaml` | The board package. Hardware only: MCU, both I2C buses, charger, fuel gauge, alert inputs, user rail, status LED. |
| `modules/common.yaml` | Logging over USB and diagnostics every device wants. No networking, no name. |
| `modules/setup.yaml` | The cell settings (chemistry, capacity, energy, cell charge voltage, charge current, thermistors, highest charging temperature, termination current) kept in flash, the guided first-time setup the SunSprout Monitor integration runs (`get_setup_info`, `setup_battery`, `scan_i2c`) and the recorded setup state. Any device file can include it; see [Using the setup without the factory image](#using-the-setup-without-the-factory-image). |
| `modules/provisioning.yaml` | The setup mode for a board that ships with no credentials: Improv over USB and Bluetooth, the setup access point and portal, the five-minute window, the status LED and the BOOT-button reset. The factory image is `setup.yaml` plus this; leave it out when your device file has its own WiFi and API key. |
| `modules/deep-sleep.yaml` | Optional deep sleep for battery or solar hubs. Leave it out while setting a board up. |
| `modules/satellite.yaml` | One SunSprout Satellite on the user bus, as its own Home Assistant device: four soil moisture percentages (and voltages), and a soil temperature. Include it once per satellite with `vars`. |
| `modules/satellite-address.yaml` | Optional: two selects on a satellite's device to choose its ADS1115 and DS2482 I2C addresses from Home Assistant, applied at the next boot. |
| `modules/wizard.yaml` | A setup wizard for Home Assistant 2026.11 and later: three pages that point at the battery, input and charging entities. Included in every factory image; add it to your own device file the same way. Older Home Assistant versions ignore it, but it needs an ESPHome release with `api: wizard:` (2026.11 or later). |
| `modules/debug.yaml` | Bench diagnostics for any image: DEBUG logging, an I2C scan button that lists the addresses found on each bus, a charger and gauge status line, ESP32 memory, loop time, temperature and WiFi details, restart buttons, and the charger register check with its counters. Not for shipping. |

### Devices

| File | What it is |
|---|---|
| `devices/factory.yaml` | A factory image with no credentials. It starts in setup mode so the end user supplies the WiFi. |
| `devices/factory-satellites.yaml` | The factory image plus two satellites, with the I2C addresses chosen from Home Assistant. |
| `devices/factory-debug.yaml` | The factory image plus `modules/debug.yaml`. |
| `devices/factory-satellites-debug.yaml` | The two-satellite factory image plus `modules/debug.yaml` and a Check Satellite Chips button that compares each satellite's configured addresses with what answers on the bus. |

Every release attaches the `.factory.bin` (full image, written at offset `0x0`) and `.ota.bin`
(app only) of all four, with one `SHA256SUMS`.

### Examples

| File | What it is |
|---|---|
| `examples/example-device.yaml` | A complete device: the hub, common and deep-sleep modules plus a name, WiFi, the Home Assistant API and OTA, all from `secrets.yaml`. Copy this to make your own. |
| `examples/example-device-with-setup.yaml` | `example-device.yaml` plus the cell settings and the guided setup (`modules/setup.yaml`) and the wizard, with your own WiFi and API key. |
| `examples/example-satellites.yaml` | `example-device.yaml` plus two satellites, one with its address jumpers changed. |

Use a module or device from your own device file with, for example:

```yaml
packages:
  hub: github://JohnNeville/SunSprout-firmware/modules/hub.yaml@main
  common: github://JohnNeville/SunSprout-firmware/modules/common.yaml@main
```

Pin `@main` to a release tag such as `@v2026.10.22.1` to stay on a version you have tested.

The old paths `sunsprout-factory.yaml`, `sunsprout-hub.yaml`, `sunsprout-common.yaml` and
`sunsprout-deep-sleep.yaml` in the repository root are stubs that point at the new files. They
stay so devices already adopted in the ESPHome dashboard, and device files that use those URLs,
keep building. Use the new paths for anything new.

The two chip drivers live in a separate repository,
[esphome-bq-drivers](https://github.com/JohnNeville/esphome-bq-drivers), because they are
drivers for stock TI parts rather than anything specific to this board. The board package
pulls them in through `external_components`.

## Flash a board

```bash
pip install esphome
```

Create `secrets.yaml` next to the config with `wifi_ssid`, `wifi_password`,
`fallback_password` and `api_encryption_key`, then:

```bash
esphome run examples/example-device.yaml
```

Hold `SW2` (boot) while pressing `SW1` (reset) to enter download mode for the first flash.
After that, OTA works.

A device file needs its own `esphome:` block with a `name`, plus whatever networking you want.
The packages deliberately contain neither, so the same hardware description serves a
fully configured device and a factory image:

```yaml
substitutions:
  name: sunsprout
  friendly_name: Sunsprout

packages:
  hub: !include modules/hub.yaml
  common: !include modules/common.yaml
  # deep_sleep: !include modules/deep-sleep.yaml   # once the board is set up

esphome:
  name: "${name}"
  friendly_name: "${friendly_name}"

api:
  encryption:
    key: !secret api_encryption_key

ota:
  - platform: esphome
    encryption:      # reuses the API key; a separate OTA password is deprecated

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  fast_connect: true
```

Logs come out of the USB-C port, not UART0: `modules/common.yaml` sets
`logger: hardware_uart: USB_SERIAL_JTAG`. The port resets and re-enumerates on every reboot,
so use a terminal that reconnects, such as `tio /dev/ttyACM0` or `esphome logs`.

## Factory image and setup mode

`devices/factory.yaml` is for shipping a board whose owner is not you. It has no WiFi
credentials, no API encryption key and no OTA password, and it leaves deep sleep out so an
unconfigured board stays awake. The API has encryption turned on with no key: the first client
to connect, normally Home Assistant, sets a random key, and the board keeps it. The key is only
accepted while the five-minute setup window is open, so connect within five minutes of power-up
(or power-cycle the board to open the window again). Until a key is set the board counts as
unprovisioned, so a board that has WiFi but has not met Home Assistant yet will still reach the
setup timeout and flash its LED fast. Adopting the board in the ESPHome dashboard gives it a
key from the dashboard instead. On first boot the board starts its own access point
(`Sunsprout Setup`) and offers four ways to join a network:

- **Improv over USB.** Flash from a browser with ESP Web Tools and it asks for the SSID and
  password straight away (`improv_serial`).
- **Improv over Bluetooth, from a phone.** Connect with any Improv Bluetooth client, then
  press the BOOT button (`SW2`) within a minute. The button press authorises the change, so
  someone in range cannot set the network on their own.
- **Captive portal.** Join the access point and the portal opens a WiFi picker.
- **Adopt in the ESPHome dashboard.** The `dashboard_import` entry makes the board appear as
  discovered. Adopting it writes a normal device file that pulls the factory file in as a
  package and adds secrets, so the owner can then add `modules/deep-sleep.yaml`, change the
  substitutions, or anything else, without editing the factory file.

Setup stays open for five minutes after power-up and only while the board has no network.
If it is still unprovisioned then, the access point, the portal and both Improv transports
close and the status LED flashes fast. Cycle the power to open the window again. The LED is ESPHome's
own `status_led`: it pulses slowly on a warning (including "online, waiting for a client such as Home Assistant"),
flashes fast on an error (including the setup timeout) and is off otherwise, and nothing
about it is saved, so a blink never comes back after a reboot. The factory image therefore has no
"Status LED" light entity; the hub package's light is still there for your own device files.

To start again, hold the BOOT button (`SW2`) for ten seconds. The LED flashes fast for a
second and a half, then the
board erases its saved settings, including any WiFi credentials, and restarts in setup mode.
The button is the one that pulls `GPIO28` low; the RESET button (`SW1`) cannot be used for
this because it pulls the chip's EN pin, which the firmware cannot read. Holding BOOT while
the board powers up still enters the download mode as before.

### Setting the cell

The factory image does not need a rebuild to match the cell. Once the board is on the network
it shows eight settings in the configuration section of its page in Home Assistant (or the
ESPHome dashboard):

| Entity | Default | What it does |
|---|---|---|
| Cell Chemistry | LiFePO4 | `LiFePO4` charges to 3.65 V; `Li-ion` charges to 4.2 V. Also sets the gauge's LFPRelax bits. |
| Battery Capacity | 6000 mAh | Sets the gauge's design capacity, and the charge termination current (C/10) for Li-ion. A LiFePO4 charge always terminates at 40 mA, so the gauge's 150 mA taper threshold is reached first and it can set the full flag. |
| Battery Energy | 19200 mWh | The gauge's design energy. Filled in from the capacity (x 3.2 V for LiFePO4, x 3.7 V for Li-ion) whenever the capacity or chemistry changes; edit it afterwards if the datasheet differs. 32767 mWh is the most the gauge can hold. |
| Cell Charge Voltage | 3.65 V | The most each cell is charged to. It is set to the chemistry's standard (3.65 V LiFePO4, 4.2 V Li-ion) whenever the chemistry changes. A cell whose data sheet gives a **lower** limit, a 3.6 V LiFePO4 cell for example, can be charged to that. It can only lower the limit: the charger driver ignores (and logs) a value above the standard, and keeps a lower one (with a warning when it is more than 0.30 V under, since the cell then stores much less energy). A board that had a chemistry saved before this setting existed starts at 3.65 V, which is safe for Li-ion too, until the pack is confirmed in the setup. Check it against the cell's data sheet, because it is what protects the cell. |
| Default Charge Current | 1000 mA | The charge current applied at every boot, up to the board's 2000 mA limit. "Charge Current Limit" changes the live value but is forgotten at the next reset. |
| Max Charge Temperature | 45 °C | The cell's highest charging temperature (30 to 53 °C), from its data sheet. Charging is held off from it and resumes 2 °C lower. The charger's own warm range is moved to the next step above it (40, 45, 50 or 55 °C) and set to suspend charging there, so the charger keeps running from the input instead of tripping its battery over-voltage protection on a charged cell. Home Assistant may show it in °F. |
| Termination Current | 40 mA | The charge-termination current (40 to 1000 mA, steps of 40). Filled in from the chemistry and capacity when either changes: 40 mA for LiFePO4, C/10 for Li-ion. The fuel gauge's taper current follows it, 110 mA above, so the gauge sees the end of the charge and sets the full flag before the charger stops. |
| TS Enable | Both | Which thermistors are fitted: the charger's (`J302`) and the fuel gauge's (`J401`). `Both` needs both. `Charger Only` makes the gauge use its own temperature sensor. `Gauge Only` and `None` make the charger ignore its thermistor input, so a pack with no thermistor there can charge; that turns off the charger's temperature protection, so the cell is no longer kept from charging while hot or frozen. Without the charger's thermistor the charger reads "too cold" and does not charge; without the gauge's, the gauge reads about -40 C and reports "Charge inhibited". |

The values are kept in flash and written to the charger and the fuel gauge at every boot. The
gauge compares each value with its data flash first and only writes what differs, so this does
not wear it. Improv and the setup portal can only take a WiFi name and password, so these are
set after setup rather than during it.

Until they are changed the board assumes a 6000 mAh LiFePO4 cell. That is the safe default: it
charges to 3.65 V, which cannot overcharge either chemistry, while the 4.2 V limit is only
applied once `Li-ion` is chosen. Choose the chemistry that matches the cell; a LiFePO4 cell on
the 4.2 V limit is damaged.

One limit applies: the fuel gauge's chemistry table (the 400-series profile LiFePO4 needs for an
accurate Battery Level) cannot be written over I2C. These settings cover everything else; the
table is loaded when the gauge is programmed at the factory with bqStudio.

Build the image with `esphome compile devices/factory.yaml` and flash the
`.factory.bin` at offset `0x0`.

### Setup actions and the recorded setup

The factory image has two Home Assistant actions (`esphome.<device>_<action>`) that the SunSprout Monitor integration uses for a guided first-time setup:

- `get_setup_info` returns, without changing anything, the six cell settings, the gauge chemistry ID, the firmware version, whether charging is on and the setup state below.
  The gauge chemistry ID entity stays disabled by default; this is how the integration reads it.
- `setup_battery` takes `chemistry`, `capacity_mah`, `energy_mwh` (0 works it out from the capacity), `cell_charge_voltage_mv` (optional; 0 or left out is the chemistry's standard, otherwise 3350 mV up to the standard and never above), `charge_current_ma`, `thermistors`, `max_charge_temperature_c` (optional; 0 or left out is 45) and `termination_current_ma` (optional; 0 or left out is automatic), checks the ranges, writes the eight settings above,
  waits for the charger and gauge to be written, reads the values back and, only if they match, records the setup. It never turns charging on.

- `scan_i2c` returns, without changing anything, which of the addresses a satellite's chips can use (0x18 to 0x1B and 0x48 to 0x4B) answer on the user I2C bus, and whether the user 3V3 rail is on. An answer does not say which chip it is. The integration uses it to show only the satellite addresses that exist.

The record is two numbers kept in flash: the setup schema (`setup_schema` in `devices/factory.yaml`, raised whenever a new setup item is added) and a hash of the schema and the six values (setup schema 2 added the cell charge voltage, so a board set up on an older firmware reports `outdated` until the guide is run again).
It survives reboots, updates and removing the Home Assistant integration; the BOOT-button factory reset erases it with the other settings. **Setup Status** (a diagnostic entity, disabled by default) and
`get_setup_info` report it as:

| State | Meaning |
|---|---|
| `unset` | No setup has been recorded |
| `complete` | Recorded for this firmware's setup, and nothing changed since |
| `outdated` | This firmware added setup items after the recorded setup |
| `modified` | The values were changed after the recorded setup (for example by hand in Home Assistant) |

## Using the setup without the factory image

The cell settings and the guided first-time setup are not tied to the factory image. Add `modules/setup.yaml` to a device file that has the hub and
common packages and its own WiFi, API key and `ota:`, and it has the same Cell Chemistry, Battery Capacity, Battery Energy, Cell Charge Voltage,
Default Charge Current, TS Enable, Max Charge Temperature and Termination Current settings, the `get_setup_info`, `setup_battery` and `scan_i2c` actions the SunSprout Monitor integration uses,
and the recorded setup state:

```yaml
packages:
  hub: !include ../modules/hub.yaml
  common: !include ../modules/common.yaml
  setup: !include ../modules/setup.yaml
  wizard: !include ../modules/wizard.yaml   # optional, the Home Assistant 2026.11 wizard
```

The factory image is exactly these packages plus `modules/provisioning.yaml`, which adds the setup mode for a board with no credentials (Improv, the
access point and portal, the five-minute window, the status LED and the BOOT-button reset). A device that gives its WiFi and API key in the file, from
secrets and with a static address for instance, leaves `provisioning.yaml` out. Nothing else differs.

The first boot uses the substitutions (`battery_capacity`, `battery_energy_mwh`, `cell_charge_voltage`) and the two selects' first-boot options, so
set them for your pack in the device file and the first boot already matches it, before the setup has been run. `examples/example-device-with-setup.yaml`
shows all of it.

## Using a standard lithium-ion cell

The defaults describe a 6000 mAh LiFePO4 cell. For a standard 3.7 V lithium-ion or LiPo
cell, override these substitutions in your device file:

| Substitution | LiFePO4 default | Standard Li-ion | Why |
|---|---|---|---|
| `cell_chemistry` | `lifepo4` | `li_ion` | Charge limit: 3.65 V becomes 4.20 V. |
| `battery_capacity` | `6000` | your cell, in mAh | The gauge's design capacity, and C/10 charge termination for Li-ion (LiFePO4 terminates at 40 mA). |
| `battery_energy_mwh` | `19200` | capacity × 3.7 | The gauge's design energy; the default is capacity × 3.2 V. |
| `lifepo4_relax` | `true` | `false` | Only applies once a LiFePO4 chemistry is in the gauge. |
| `charge_current` | `1000` | at most your cell's rating | The ceiling stays 2000 mA whatever you set. |

```yaml
substitutions:
  cell_chemistry: "li_ion"
  battery_capacity: "3000"        # mAh
  battery_energy_mwh: "11100"     # 3000 mAh x 3.7 V
  lifepo4_relax: "false"
  charge_current: "1000"
```

The gauge ships with a lithium-ion chemistry profile, so a standard 4.2 V cell needs none of
the bqStudio work described under *Fuel gauge setup* below. Set `apply_configuration: true`
once with the cell attached to write the capacity and energy, then run the two offset
calibrations. Check the **Gauge Chemistry ID** entity afterwards to confirm the profile.

`li_ion_4_35` and `li_ion_4_40` raise the charge limit for high-voltage cells, but the gauge
profile does not follow automatically; those cells need a matching chemistry loaded.

The battery thermistor requirement is unchanged: fit a 103AT-type 10 kΩ NTC at `J302`, or the
charger will not charge.

## Pin map

| GPIO | Net | Use |
|---|---|---|
| GPIO2 | `SDA_INT` | Internal I2C data (`LP_I2C_SDA`) |
| GPIO3 | `SCL_INT` | Internal I2C clock (`LP_I2C_SCL`) |
| GPIO4 | `FG_ALERT` | Fuel gauge alert, active low |
| GPIO6 | `LED1_CTRL` | Status LED |
| GPIO8 | `CHG_INT` | Charger interrupt, active low |
| GPIO9 | `SDA_USER` | User I2C data |
| GPIO10 | `SCL_USER` | User I2C clock |
| GPIO23 | `EN_3V3_USER` | Enables the switched user rail |

| Device | Bus | Address |
|---|---|---|
| BQ25798 charger | internal | `0x6B` |
| BQ34Z100 fuel gauge | internal | `0x55` |

See [ESP32-C5 module](https://github.com/JohnNeville/SunSprout/blob/main/docs/hub/modules/esp32-c5-mcu.md) for the full pin assignment.

## The two I2C buses

The ESP32-C5 has one general-purpose I2C controller and one low-power controller. The
low-power controller is hard-wired to **GPIO2 for SDA and GPIO3 for SCL**, and that is
exactly how `SDA_INT` and `SCL_INT` are routed. The internal bus takes the low-power
controller (`low_power_mode: true`), the user bus takes the general-purpose one, and both
run at the same time.

**Do not move either internal-bus pin.** The low-power controller works on no other pair.
Put `SCL_INT` anywhere else and both buses end up competing for the single general-purpose
controller, which ESPHome refuses to build.

GPIO3 is also `MTDI`, a strapping pin that selects the SDIO sampling edge alongside GPIO25.
It defaults to floating and the bus pull-up latches it to 1 at reset. This board does not
use SDIO, so that has no effect — and GPIO2 (`SDA_INT`) is the `MTMS` strapping pin under
the same pull-up, so the design already carries this condition.

## Things the firmware must get right

**The charge voltage.** The charger reads the `PROG` resistor at power-on and comes up
configured for a 1S **4.2 V** cell. A LiFePO4 cell charges to 3.65 V.

The board package declares `chemistry: lifepo4`, and the driver derives the charge voltage
limit from that, writes it during setup, and rewrites it after any register reset. There is
deliberately **no charge-voltage slider** — a limit that protects the cell should not be
something anyone can drag in Home Assistant.

If you fit a different cell, change `cell_chemistry` in the substitutions. The accepted
values are `lifepo4`, `li_ion`, `li_ion_4_35` and `li_ion_4_40`.

**The charge current ceiling.** `R302` and `R303` cap the *input* current at roughly 2 A in
hardware — nearer 2.0 A on USB-C and 2.14 A on a high-voltage solar input, because the
divider is referenced to the input-dependent `REGN` rail. There is no equivalent hardware
limit on the charge current, and in buck mode the charge current can exceed the input
current, so `max_charge_current: 2000` in the board package is what keeps the 2 A copper
safe. Do not raise it.

**The watchdog stays off.** The charger's I2C watchdog reverts the charge voltage and
current to the `PROG` defaults when it expires — which for the voltage means 4.2 V. The
board package disables it.

**The register check is a bench diagnostic.** The shipped images set `register_check: off`. A debug image
(`modules/debug.yaml`) runs it in `watch` mode: every 5 s it re-reads the charger and logs and counts any setting
that no longer matches what the firmware asked for, without writing anything. The **Register Corrections**
diagnostic counts those checks, so a difference that lasts counts every time, and **Last Register Correction** says
which register. The charger changes some bits itself as a panel appears and fades. Set the `debug_register_check`
substitution to `enforce` to write drifted settings back and clear the input lockout (`EN_HIZ`) every 30 s; this is
for experiments and is not recommended. A roof board that never wrote anything started charging at dawn by itself.

**`ship_fet_present: true` is what makes the reboot button work.** `Q3` is the ship FET on
`SDRV`. The charger locks `SDRV_CTRL` — and `EN_BATOC` — at 0 until `SFET_PRESENT` is set,
so without this flag the ship-mode and power-cycle controls exist but do nothing. The
driver rejects the config outright rather than let that happen quietly.

## Rebooting the board

**Power Cycle Board** opens `Q3` for about 350 ms and closes it again. Everything on the
`SYS` rail loses power — the regulator, the MCU, the internal I2C pull-ups, both STEMMA QT
ports and the user rail — so the board reboots. The board package sets
`ship_fet_action_delay: false`, otherwise the charger waits ~10 s before acting.

**From a low pack with no input, a power cycle can leave the board off.** With `Q3` open the
charger can drop out, and below its wake-up threshold (3.25 to 3.55 V with a ship FET) it does
not close `Q3` again until USB or solar power returns. On the bench two boards restarted at
3.47 V and above and stayed off at 3.33 V and below, with or without a load. The button is not
blocked: the **Power Cycle Status** sensor reads `Risky: ...` when there is no input and the pack
is under `power_cycle_min_voltage` (3.50 V). Expect the same from the `SW3` hold, which does the
same reset. **Restart** is a software reboot that leaves `Q3` closed; it works from a low pack.

The charger stays powered, because it performs the reset itself. The fuel gauge depends on
how the board feeds it. From `3V3_SYS`, the default of the `FG_PWR` jumper, it loses power in
the reset. From the pack side of `Q3` it stays powered. A power cycle therefore **cannot clear a
stuck charger** on the I2C bus. For a wedged bus, send the nine-clock recovery sequence on `SCL`.

Holding `SW3` for about 10 seconds does the same thing in hardware, with no firmware
involved, which is the one that still works when the MCU is hung.

For a LiFePO4 cell the board sets **Minimum System Voltage** to 3.25 V
(`lifepo4_min_system_voltage`), so that MPPT can run over more of the cell's range. Lithium-ion
keeps 3.5 V. A value you set from Home Assistant is kept.

**Charger Ship Mode** and **Charger Shutdown** cut power until an adapter arrives or `SW3`
pulls `QON` low. Both are hidden by default; the charger ignores either while an adapter is
connected. Neither stops the fuel gauge's standing draw, so neither gives true zero-draw
storage — unplug the pack at `J4` for that.

## Fuel gauge setup, once per board

The gauge ships with a lithium-ion chemistry profile (`Device Chemistry` defaults to
`LION`). A LiFePO4 cell needs a 400-series one, and until it is loaded the state of charge
is wrong no matter what else is configured.

**There is no I2C command that sets the chemistry** — `CHEM_ID` only reports it, and the
only selection path TI documents is the BQChem feature in bqStudio (datasheet §8.1.2.1.6).
But the chemistry lives in ordinary data flash, which §7.2.3.1 says is reachable through
bqStudio *or* through data flash block transfers — the same protocol this driver already
uses for capacity and calibration. The datasheet calls the captured result a Golden Image
File that "can then be written to multiple battery packs".

So: **bqStudio once, to obtain the values; not once per board.** After that the bytes can
be replayed over I2C. What bqStudio supplies is the table contents, not exclusive write
access — the datasheet does not publish them.

Everything else the gauge needs *can* be written from firmware. The `bq34z100` block lives
in the board package, so reach it from your device file with its `fuel_gauge` id and set
`apply_configuration: true` with a cell attached, then reflash:

```yaml
sensor:
  - id: !extend fuel_gauge
    apply_configuration: true
```

The driver writes Design Capacity, Design Energy, cell count, the Pack Configuration bits and
the `R404` sense-resistor calibration, comparing each value first so it does not wear the
flash, and reading each one back to confirm. Then, with the pack at rest and no current
flowing, press **Calibrate Gauge Current Offset** and **Calibrate Gauge Board Offset**.

Set `expected_chem_id` to the chemistry you loaded and the driver will log an error at
boot if the gauge is running something else.

### The alert pin

The gauge's `ALERT` output is wired to `FG_ALERT` on GPIO4, but the gauge ships with its Alert
Configuration register at 0, so the pin never goes low. Choose which gauge flags drive it with
`alert_configuration`, in the same `!extend` block (it is only written when
`apply_configuration: true`):

```yaml
sensor:
  - id: !extend fuel_gauge
    apply_configuration: true
    alert_configuration: [low_charge, critical_charge]
```

The flag names are listed in the
[driver README](https://github.com/JohnNeville/esphome-bq-drivers#alert-pin). The board package
leaves the **Fuel Gauge Alert** input disabled by default; enable it in Home Assistant to see the
pin. The driver clears a pending alert whenever it reads the gauge's flags, so the pin can go
high again at the next poll.

## Choosing which input powers the board

**Input Selection** is a drop-down with Auto, Force USB, Force Solar and Off. It replaces the
old per-port switches, which only decided whether an input could turn on and did nothing to an
input that was already live. **Active Input** shows which port is feeding the board.

- **Off** forces both input drivers off. The board runs from the battery and does not charge,
  and with no battery fitted it loses power.
- **Force USB** and **Force Solar** are preferences, not locks. The charger turns an input on by
  itself when it sees a valid one, and nothing can make it refuse one, so with USB plugged in
  Force Solar cannot hold. The drop-down then falls back to Auto and the log says so.
- Changing the selection can briefly cut the supply, because the input has to be opened and
  the charger has to wait for `VBUS` to fall before the drivers come back. A change that keeps
  the port already feeding the board does not.
- The choice is not remembered over a restart. The charger starts in Auto.

## Solar tracking

The BQ25798 tracks the panel's maximum power point itself. It stops switching every couple
of minutes, measures the open-circuit input voltage, and sets `VINDPM` to a fraction of it.
Turn it on with the **Enable MPPT** switch — the board package enables it by default.

This is why there is no separate power monitor on the board and no VINDPM-chasing script
in the configuration.

## Licence

The configuration in this repository is released under the [MIT licence](LICENSE), the same as
[esphome-bq-drivers](https://github.com/JohnNeville/esphome-bq-drivers). The board design is
under the CERN Open Hardware Licence in [SunSprout](https://github.com/JohnNeville/SunSprout).

A compiled firmware image also contains ESPHome's C++ runtime, which is GPLv3. If you distribute
images, offer the corresponding source: this repository, the driver repository and the ESPHome
version you built with.
