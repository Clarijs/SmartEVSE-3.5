# Changelog — Clarijs edition

[← Back to the overview](README.md)

Changes of this fork on top of [dingo35/SmartEVSE-3.5](https://github.com/dingo35/SmartEVSE-3.5).
Every change is added to **Unreleased** first; at the next release that section gets the version number.

## Unreleased

- **Merged dingo35 master** (up to ceaf21b):
  - **Ethernet (CH390D): upstream hardening by Michael Stegen** (591519f), which replaces this fork's own
    RX workaround: the FIFO is reset with RX stopped, a "frame ready" flag with nothing readable is only
    acted on when the read and write pointers really differ (no needless restarts on an empty FIFO),
    error frames are skipped without passing the write pointer (a likely cause of the pointer desync),
    TX memory is only written after the previous frame was sent, the link status is cross-checked, idle
    HTTP connections are closed after 15 s, and OCPP uses the already mounted file system. This fork keeps
    one extra safety net: when the link is up but nothing at all is received for 30 s, the receiver is
    restarted.
  - Virtual meters no longer claim Modbus responses (c2c5568, SmartEVSE/SmartEVSE-3#160).
  - Home Assistant: "EV Time Until Full" announces its unit as `min` instead of `m` (#447).
  - Wi-Fi connects to the strongest access point when several broadcast the same network (#451).
  - RFID: a 1-Wire RFID reader can also be connected to the EXT port (ceaf21b). A reader on the SW
    connector works as before.
- **Fix: Ethernet stayed down until a reboot.** On 28 Nov the charger lost Ethernet at 17:20 with the
  cable plugged in (switch port LEDs off) and ran on Wi-Fi for two days; only a reboot, which resets the
  CH390D at start-up, brought the link back. After this fork's report Michael Stegen added a link
  supervisor upstream (97314b7), which replaces this fork's own version: when the link stays down for 5 s
  the chip is reset (repeated every 30 s), and when the PHY has link but the MAC does not for two polls in
  a row the chip is reset immediately. With the cable really unplugged this is harmless.
- **Fix: a current override could exceed the cable limit.** On the socket version the charge current is
  capped to the cable's rating (proximity pin), and an OCPP limit can lower it further; a current override
  (REST `override_current`, MQTT `Set/CurrentOverride`, Home Assistant *Charge Current Override*, EVCC)
  replaced that cap instead of staying under it. The override is now limited by both, so the cable is
  never overloaded.
- **Current override out of range is clamped instead of ignored.** A value above MaxCurrent (or below
  MinCurrent) was refused, over REST still with HTTP 200, and the previous override stayed active until a
  reboot: EVCC asking 14 A on a 13 A charger kept charging at 6 A (dingo35/SmartEVSE-3.5#444). The value
  is now clamped to MinCurrent..MaxCurrent and REST returns the value that is used.

## v3.11.3-Clarijs.6 — 27 Nov 2026

- **Ethernet: diagnostic sensors removed.** The Ethernet fixes are done, so all `Eth …` sensors are gone:
  `Eth Rx Overflow`, `Eth Rx Resync`, `Eth Tx Busy`, `Eth Rx Busy Loops`, `Eth Rx Kick`, `Eth Rx Reset`,
  `Eth Rx Zero`, `Eth Last Stall` (MQTT and Home Assistant) and `eth.diag` in `/settings`. Their Home
  Assistant entities are removed automatically and the stored stall snapshot is erased. The fixes stay
  (receiver restart after 1 s, 30 s watchdog); a stall snapshot is now only written to the log.
- **Monthly peak: the meter is the reference.** A monthly peak received from the meter (`/Set/CapacityPeak`,
  REST `capacity_peak`, HomeWizard P1) is now taken over exactly, also when it is lower than the peak the
  SmartEVSE calculated itself. That own calculation uses the energy counter in whole Wh (4 W steps per
  quarter) and its own clock, so it could end a few W higher and then stayed there (seen: 2812 W on the
  SmartEVSE, 2811 W on the meter). A lower peak is always the safe side. Still refused: values below
  2500 W, and anything in the first quarter of a month. Without a meter value the own calculation stays.
- **Smart mode: no longer stays up to 0.3 A below the limit.** When there is room, the charge current
  rises by 1/4 of the free headroom per mains measurement. Currents are whole tenths of an ampere, so with
  0.1-0.3 A of headroom that quarter was 0 and the current never rose further: up to ~70 W unused under a
  capacity ceiling (median ~80 W below the monthly peak over 129 charging quarters). It now rises by at
  least 0.1 A while there is room; going down is still immediate.
- **Capacity margin: minimum 20 W.** Because Smart mode now settles right at the ceiling, a margin of 0 W
  left no room for the 0.1 A rounding and the delay of the car, and pushed the grid just above the
  threshold of a peak-shaving home battery (which then kept discharging into the car). Lower values from
  the web page, MQTT `Set/CapacityMargin`, REST `capacity_margin` or older settings are raised to 20 W.
  Measured with margin 20 W: four quarters in a row at 2745–2764 W with a 2812 W peak, battery idle.
- **MQTT: publish only what changed.** The status topics are still checked every 10 seconds, but a topic
  is only sent again when its value changed, plus once a minute as a heartbeat. After a (re)connect
  everything is sent once. Far fewer messages for the broker and Home Assistant; values that change
  still arrive just as fast. Idea from [basmeerman/SmartEVSE-3.5](https://github.com/basmeerman/SmartEVSE-3.5).
- Merged dingo35 master: **Ethernet (CH390D) no longer stalls under load.** A missed interrupt could stop
  receiving for 1 s, and a corrupt packet could cause a loop of resets while traffic continued.
- **Ethernet diagnostics.** New diagnostic sensors `Eth Rx Overflow`, `Eth Rx Resync`, `Eth Tx Busy` and
  `Eth Rx Busy Loops` (also under `eth.diag` in `/settings`). When nothing is received or sent for 60 s
  while the cable is connected, the chip registers and counters are stored once in flash and shown after
  the next restart as `Eth Last Stall`. Meant to find the cause of a network lockup after the CH390D fix.
- **Fix: Ethernet could stay deaf until a power cycle** (found with the diagnostics above). After a bad
  frame the CH390D could still hold received data while its "packet received" interrupt was already
  cleared; nothing read the buffer again, it filled up and every new frame was dropped. The driver now
  also drains the buffer when the chip reports data waiting, keeps reading after a bad frame, and
  restarts the receiver when nothing arrives for 30 s with the cable connected. New diagnostic sensors
  `Eth Rx Kick` and `Eth Rx Reset` count how often that safety net was needed.
- **Fix: `Eth Last Stall` stayed empty when the 30 s receiver restart kicked in.** The snapshot was only
  taken after 60 s without traffic, but the restart already brings the network back after 30 s, so a
  stall that was caught never left a trace (seen on 17 Nov: network gone for 32 s, `Eth Rx Reset` 1,
  `Eth Last Stall` still from the previous firmware). The chip registers and counters are now stored just
  before each receiver restart (`why=rxwd`, once per stall), the 60 s snapshot stays for other stalls
  (`why=idle`). The flash write happens in the main loop, not in the Ethernet task.
- **Fix: Ethernet stall recovered after 1 s instead of 30 s** (found with the snapshot above, 17 Nov 18:09).
  The CH390D reported a frame waiting while the byte at its read pointer was 0x00; the driver took that
  as "no frame", never resynced, the buffer filled up and nothing was received until the 30 s restart —
  long enough for a mains-meter communication error. When this lasts 1 s the receiver is now restarted at
  once. New diagnostic sensor `Eth Rx Zero` (REST `eth.diag.rx_zero`) counts it; the snapshot gets
  `why=zero` and a `zero=` counter. The 30 s restart stays as a last resort.
- **Ethernet: test counters removed.** The traffic-mix sensors of the test builds (unicast / multicast /
  broadcast, ARP, top senders) have done their job: the traffic was normal (~7 unicast, ~1.5 multicast,
  ~1 broadcast frames/s after turning off Loop Prevention on TP-Link Easy Smart switches) and does not
  explain the stalls. Their Home Assistant entities are removed automatically. The fixes and the basic
  diagnostics (`Eth Rx Overflow/Resync/Kick/Reset/Zero`, `Eth Last Stall`) stay.
- **Dashboard: "Live power" replaces the 10-minute chart.** One row House · Grid · Battery · Car with
  moving dots in the direction the energy flows (line thickness follows the power) and a status line in
  plain words, e.g. "The home battery helps the car with 1.29 kW" or "the battery stays out of the car".
  Without a home battery the battery circle is hidden. House is calculated (grid − car − battery), so it
  turns negative and green when solar produces more than the house uses.

## v3.11.3-Clarijs.5 — 11 Nov 2026

- **Home battery: peak-shaving SoC (Smart mode).** The state of charge is back in `Set/HomeBatteryPower`
  (`1250:48`, REST `battery_soc`) and there is one new setting, **Peak Shaving SoC** (`Set/HomeBatteryPeakShavingSoC`,
  REST `home_battery_peak_shaving_soc`, Home Assistant number *Home Battery Peak Shaving SoC*, field *Peak shaving below* on
  All settings; 0 = off). Below that SoC a discharging battery counts as grid import in Smart mode, so
  the EV cannot empty the part of the battery kept for peak shaving. Above it nothing changes.
  Measured why: after a Huawei calibration the battery (35 %) fed the EV at ~2.5 kW down to 12 %,
  below the 15 % it keeps for peak shaving. Named *Peak Shaving SoC* (first build: *Reserve SoC*; the stored value is kept). `/settings` shows `home_battery.soc`, `peak_shaving_soc`,
  `peak_shaving_active`; MQTT publishes `/HomeBatteryPeakShavingSoC` and `/HomeBatteryPeakShavingActive`.
- All settings: the home battery fields are aligned (label, field, unit).
- **CAP STOP in every capacity mode.** The LCD menu showed `CAP STOP` (Max Sum Mains Time) only in
  `CAP MODE = Fixed`, although the timer also applies to Interval, Flanders and Peak. It is now shown for
  every capacity mode, and there is a *CAP STOP (min)* field on the Capacity page of the web interface.
  Without a home battery set it to 0 or 1 minute (see the capacity tariff guide, section 6).

## v3.11.3-Clarijs.4 — 11 Nov 2026

- **New web interface.** The start page (`/`) is a visual dashboard: charging status, a capacity bar
  (other on the meter / car / room under the ceiling), the home battery (only when battery power is
  received), a 10-minute chart, big mode buttons with a short explanation and the charge current. The
  former main page with every setting is now *All settings* (`/advanced.html`). All pages (dashboard,
  all settings, capacity, update) share the same style: dark status banner, larger cards and buttons,
  toggles, a theme button (auto / light / dark) and a clearer dark mode. With an RFID reader the
  dashboard asks to present the card while access is off. Uses only the existing `/settings` API; no
  change to the charging logic.
- **Removed: Battery Guard.** `Set/BatteryGuard`, `BatteryGuardSoCHigh/Low` (MQTT, REST `battery_guard…`,
  Home Assistant entities *Battery Guard …*, the web fields) are gone; in Smart mode the home battery is
  ignored again, as in the original firmware. Not needed: with mode Peak, the measured voltage and the
  battery's peak-shaving threshold at peak − 10 W the battery stays out of the EV (measured night: 7 Wh
  from the battery during a 6.7 kWh charge, highest quarter 2706 W at a peak of 2755 W).
- **Home battery: power only.** The state of charge (`Set/HomeBatteryPower 1250:87.5`, REST `battery_soc`)
  and the setting *Full SoC* are removed. Send only the power in W; a payload with `:SoC` still works
  (the SoC is ignored). The offset stays. Used in Solar mode, as in the original firmware.
- **Sensorbox 2 on the P1 port:** the voltage of L1 from the smart meter (register 0x0002, already part
  of every reading) is used by the capacity modes instead of 230 V. With CTs only nothing changes.
  *Not tested on real hardware.*

**After updating:** old Home Assistant entities *Battery Guard …* and *Home Battery Full SoC* stay as
"unavailable"; delete them in Home Assistant. Your settings are kept.

## v3.11.3-Clarijs.3 — 10 Nov 2026

- Web: the **Help** button opens the documentation of this fork (was a 404 on dingo35).

## v3.11.3-Clarijs.2 — 10 Nov 2026

- **Battery Guard** (renamed from *Home battery protect*): in Smart mode the home battery does not charge
  the EV; while the battery discharges the charger works like Solar. MQTT `Set/BatteryGuard`,
  `Set/BatteryGuardSoCHigh`, `Set/BatteryGuardSoCLow`; REST `battery_guard…`; HA entities *Battery Guard …*.
- **Configurable timeout for the API mains meter** (`Set/MainsMeterTimeout`, 11–120 s, default 11 s).
- Smart mode: the EV's under-draw (max 1 A) is only added once the EV follows the setpoint.
- Flanders: remaining budget spread over at least 2 minutes at the end of a quarter (experimental).
- Merged dingo35 master (#433 regulation per switched phase, #415 HomeWizard signed power).
- New documentation: README, guides and troubleshooting.

## v3.11.3-clarijs.1 — 9 Nov 2026

First release of this fork:

- Monthly capacity peak synced from the meter (`Set/CapacityPeak`), published and stored.
- Max Sum Mains in 0.1 A steps.
- Regulation per switched phase.
- Measured mains voltage (API 6th value, Modbus `U_REG`, HomeWizard); monthly peak from a HomeWizard P1.
- CAP MODE **Peak** and configurable margin.
- Home battery in watts (`Set/HomeBatteryPower`, offset, full SoC) and home battery protect with SoC window.
- Smart mode start current fixed; setpoint capped at the measured headroom.
