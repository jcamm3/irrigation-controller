# Irrigation Controller

A three-zone irrigation controller on a LilyGO T-Relay running ESPHome. It is built on ESPHome's sprinkler component, which runs the zones in order, drives the pump with the valves, and handles pause/resume and the run-time multiplier. Schedules, rain delays and water metering are configurable from the web UI or Home Assistant.

**Version 1.10.1** · [Changelog](CHANGELOG.md) · Requires ESPHome 2026.9 or newer

![Web page (example readings)](docs/web-ui.png)

**How to use it:** see the [how-to guide](docs/HOWTO.md) for the web page, settings, alerts and troubleshooting.

## Features

- 3 zones with their own run time (1–240 min) and enable switch, plus a shared pump relay
- 3 daily start times, each with its own enable switch, on the days of the week you choose
- **Seasonal Adjustment** (0.5–1.5×) scales every zone's run time
- Manual cycle start/stop, **Pause** / **Resume** that keep the remaining zone time
- 24 h and 48 h rain delays that survive a reboot, and automatic skipping when Home Assistant forecasts rain
- Pulse flow meter: flow rate, gallons today and lifetime gallons (kept across reboots)
- Daily summary, next scheduled start, countdown and active-zone time remaining
- Web interface (ESPHome web server v3) and encrypted Home Assistant API and OTA

## Hardware

| Component | Details |
|---|---|
| Controller | LilyGO T-Relay (ESP32, 4 relays) |
| Valves | 3 solenoid valves (12 V or 24 V) |
| Pump | Pump relay or contactor on the 4th relay |
| Flow meter | DFRobot SEN0550 (150 pulses/L); SEN0217 supported by changing `flow_multiplier` |
| Home Assistant | `binary_sensor.will_it_rain_today_owm` (OpenWeatherMap) and `weather.home` |

## Wiring

| Signal | GPIO | Notes |
|---|---|---|
| Pump relay | GPIO21 | |
| Zone 1 valve relay | GPIO19 | |
| Zone 2 valve relay | GPIO18 | |
| Zone 3 valve relay | GPIO5 | |
| Flow meter pulses | GPIO4 | |
| Status LED | GPIO25 | Inverted |

## Getting Started

1. Copy `irrigation-controller.yaml` into your ESPHome config folder (`/config/esphome/` on Home Assistant), and the shared files from [esphome-common](https://github.com/jcamm3/esphome-common) into its `common/` folder (once per Home Assistant). Fonts are downloaded from Google Fonts when it compiles.
2. Add the keys from [`secrets.example.yaml`](secrets.example.yaml) to that Home Assistant's `secrets.yaml`.
3. Install from the ESPHome dashboard (USB the first time, then over the air).
4. Open `http://<device-ip>` (digest login with `web_user` / `web_pass`) or adopt the device in Home Assistant. If Wi-Fi fails, the device starts a fallback hotspot named **Irrigation Fallback Hotspot**.
5. Set the zone durations, start times and active days (below).

**Moving an existing device to OTA encryption.** Updates are encrypted with the device's API key. A device still running older firmware needs one install as shipped (`allow_plaintext_upload: true`, plus its current OTA password). After it succeeds, delete `allow_plaintext_upload` and `password` from the `ota:` block and install again. If `irrigation_controller__encryption_key` holds a new key (not the one the device runs now), Home Assistant asks for it after the first install.

## Scheduling

At each enabled start time on an enabled day, the controller starts a full cycle: every enabled zone in order, each for *Zone Duration × Seasonal Adjustment*. A start is skipped, with the reason in the log, when:

- a 24 h or 48 h rain delay is on,
- Home Assistant forecasts rain today,
- **Cancel Scheduled Cycle** was used today (it resets at midnight), or
- a cycle is already running or paused.

**Pause Irrigation** closes the valves and freezes the timer; turning it off reopens the same zone for the time that was left. **Start Manual Cycle** and **Cancel Manual Cycle** start and stop a full cycle at any time.

## Water Metering

**Water Flow Rate** comes from the pulse meter. **Total Gallons Today** resets at midnight and **Total Gallons Used** is the lifetime total; both are saved on the device, so a reboot doesn't lose them. Each has a reset button under **Water Usage**. To use a different flow meter, change `flow_multiplier` at the top of `irrigation-controller.yaml`.

## License

MIT — see [LICENSE](LICENSE). © 2025–2026 John Camm
