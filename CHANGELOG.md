# Changelog

All notable changes to the Irrigation Controller. The version matches `project: version` in the YAML.

## v1.10.1 — 2026-12-15

### Changed
- The SNTP clock comes from esphome-common v2.12.0 (`time.yaml`) instead of the device's own copy. Same servers, time zone and id (`sntp_time`), so nothing changes on the device. The every-minute schedule check and the midnight reset are added to it with `!extend sntp_time`.

## v1.10.0 — 2026-12-15

### Added
- Browser upload (`ota: platform: web_server`), behind the web login: the web page now has a **Firmware update** card.

### Changed
- `wifi: reboot_timeout: 0s` now comes from esphome-common v2.11.0 (`system.yaml`); the device's own line is removed. No change in behaviour.

## v1.9.1 — 2026-12-14

### Changed
- Logging comes from esphome-common v2.9.0: compiled at DEBUG and changeable while the device runs with the new **Log Level** select in Diagnostics (back to the start level at every restart). This device starts at INFO, as before, and can be raised to DEBUG.

## v1.9.0 — 2026-12-12

### Changed
- Shorter entity names, so they fit on one line on the web page and in Home Assistant. Units move out of the names into the unit shown beside the value. Reset Water Usage Lifetime → **Reset Lifetime Water**; Reset Today's Water Usage → **Reset Today's Water**; Irrigation Daily Summary → **Daily Summary**; Schedule 1 Start Time → **Schedule 1 Start**; Schedule 2 Start Time → **Schedule 2 Start**; Schedule 3 Start Time → **Schedule 3 Start**.

### Upgrading
- Each renamed entity appears in Home Assistant as a new entity. Give it the old entity's ID (delete the old one first) to keep its history and every automation and dashboard that uses it.

## v1.8.0 — 2026-12-12

### Added
- **Power Switch** (esphome-common `power.yaml`), first row of Controls. Off: any running or paused cycle is shut down (valves and pump off), scheduled and manual starts are blocked, and Irrigation Status shows "Off". On: schedules run again; a stopped cycle is not restarted on its own. **Pause Irrigation** is unchanged and separate, for pausing a cycle during maintenance. Needs esphome-common v2.6.0 (`power.yaml`).

## v1.7.1 — 2026-12-12

### Changed
- Wi-Fi `reboot_timeout: 0s`: the controller no longer reboots (and closes its valves) after 15 minutes without Wi-Fi. Needs esphome-common v2.5.0 for the matching Home Assistant setting.

## v1.7.0 — 2026-12-11

### Changed
- **Irrigation Status** now shows the zone and time left ("Zone 2 · 12:34 left (Manual)"); Current Active Zone and Active Zone Time Remaining are gone.
- **Next Irrigation** replaces Next Scheduled Event and Next Irrigation Countdown ("Mon 06:00 (in 1d 2h 05m)").
- Removed Resume Irrigation (turning Pause off resumes), Rain Delay Status and Forecast Rain Delay (the rain delay switches and Rain Forecast Today show the same).
- Hidden (still in the firmware): Zone 1–3 Valve and Pump Control (raw relays the sprinkler drives) and the sprinkler's Start Irrigation Cycle switch (Start / Cancel Manual Cycle remain).
- Needs esphome-common v2.1.0.

### Upgrading
- Removed entities stay in Home Assistant as unavailable; delete them from the device page.

## v1.6.0 — 2026-12-11

### Changed
- Web page uses the esphome-common v2.0.0 core groups: Measurements, Controls, Settings, Device, Board I/O, Diagnostics (empty ones are not shown). Device groups: Water Usage, Zones, Schedules. The old device-specific groups and the System group are gone; Restart and Safe Mode are under Device.
- The top card shows the main readings first.
- Requires esphome-common v2.0.0: copy its `system.yaml` into `common/` together with this file.
- The sprinkler's switches (Start Irrigation Cycle, Auto Advance, Reverse, Zone 1–3, Enable Zone 1–3) are written as full switch entries so they can carry a web page group; names are unchanged.

## v1.5.8 — 2026-12-11

### Changed
- Web page groups follow the esphome-common layout (v1.5.0): device groups, then Settings, Device, System. Status LED is in the shared **Device** group (it had no group, so it showed in a second Settings card).

## v1.5.7 — 2026-12-11

### Changed
- Shorter device comment (the web page subtitle): `Irrigation zone controller`.

## v1.5.6 — 2026-12-11

### Changed
- Entity names have no emoji icons, matching the section headers: for example `Start Irrigation Cycle`, `Zone 1`, `Enable Zone 1`, `Monday`, `Rain Delay 24h`. The rain status text reads `Rain forecast today`. ESPHome builds an entity's unique ID from its name, so an existing Home Assistant install sees these as new entities: delete the old, unavailable ones under the device page.

## v1.5.5 — 2026-12-11

### Changed
- Web page section headers have no emoji icons (for example `Settings` instead of `⚙️ Settings`), matching every jcamm3 ESPHome device.

## v1.5.4 — 2026-12-11

### Changed
- Web page: uses the shared esphome-common page (`ui/`, esphome-common v1.3.0). `esphome: comment:` starts with `ui:water`, which picks the device drawing.

## v1.5.3 — 2026-12-08

### Changed
- Secrets use the names the ESPHome dashboard writes: `irrigation_controller__encryption_key` and `irrigation_controller__ota_password`.

## v1.5.2 — 2026-12-08

### Changed
- The API key comes from this device's own secret, `irrigation_controller_api_key`, instead of the shared `api_encryption_key`. OTA updates are encrypted with the same key.
- The OTA password secret is renamed `irrigation_controller_ota_password` (was `irrigation_ota_password`), so every secret starts with the device name.

## v1.5.1 — 2026-12-08

### Changed
- File renamed to `irrigation-controller.yaml`, and the device name set to `irrigation-controller` / "Irrigation Controller", to match Home Assistant. The repo, the device and the file now share one name.
- Web UI settings come from `common/web_ui.yaml` and the diagnostics from `common/system.yaml` ([esphome-common](https://github.com/jcamm3/esphome-common)) instead of a copy inside this file. Same entities as before, plus a **Safe Mode** button.

## v1.5.0 — 2026-12-06

Rebuilt on ESPHome's sprinkler component. Entity names are unchanged.

### Fixed
- The pump now runs with the zones. The old scripts switched the valves directly and never turned the pump relay on.
- Seasonal Adjustment now changes the real run time (it only changed the countdown).
- Pause closes the valves and stops the timer; Resume continues the same zone with the time that was left. Before, the timer kept running and the next zone opened on schedule.
- Cancel Scheduled Cycle stops the running scheduled cycle, not just the current zone.
- Rain delays survive a reboot. Their expiry time is saved, so they can no longer get stuck on.
- Lifetime water use is kept across reboots (it was overwritten with the pulse count since boot).
- The Daily Summary uses the right day of the week (it was off by one).
- "Next Scheduled Event" and the countdown honour the day switches and look up to a week ahead.
- Zone enable switches are honoured by every cycle.
- "Forecast Rain Delay" shows the forecast, not the manual delay.

### Changed
- One schedule check runs every minute and logs why a start was skipped.
- Today's water resets at midnight from the device clock (no Home Assistant time source).
- Flow meter constant is a substitution (`flow_multiplier`) at the top of the file.

### Changed (shared layout for all jcamm3 ESPHome projects)
- `irrigation.yaml` moved from `.esphome/` to the repository root.
- Diagnostics are one identical **📊 System** block: Status, Restart, Uptime, Uptime (formatted), WiFi Signal, Internal Temperature, IP Address, Connected SSID, ESPHome Version.
- File header, section names and web UI groups follow the shared layout; `secrets.example.yaml` lists the secrets.

### Home Assistant entity changes
- **Restart** is now a button. The old restart switch shows as unavailable and can be deleted.
- **WiFi Signal** is new. **Status** replaces "Connection Status".

## v1.4.3 — 2026-12-06
### Fixed
- Scheduled irrigation never started: the every-minute `on_time` trigger that runs
  `irrigation_script1` was removed in 1.4.2. It is back.

### Security
- API encryption key, OTA password, fallback-AP password and web UI login moved to
  `secrets.yaml` (`api_encryption_key`, `irrigation_ota_password`, `wifi_ap_password`,
  `web_user`, `web_pass`). OTA now uses the API key (ESPHome 2026.9+); see the
  comment in the `ota:` block for the two-step switch.

## v1.4.2 — 2025-07-24
### Added
- Seasonal Adjustment (`input_number.seasonal_adjustment_percent`) to scale zone run durations
- Manual Rain Delay override (`input_boolean.rain_delay_manual`)
- Automated Rain Delay integration using OpenWeatherMap forecast
  - Forecast rain total and start time sensors
  - Binary sensor to determine "Will it Rain Today?"
- Integration with existing schedule logic to skip irrigation on rainy days

### Improved
- Internal logic to check both manual and automated rain delay before running any scheduled irrigation
- Enhanced debug logging at boot for configured schedule and lifetime water usage sync

## v1.4.1 — 2025-07-20
### Fixed
- Corrected `pulse_meter` logic for total and daily water usage tracking
- Daily reset of water usage and `daily_gallons_used` calculation

### Added
- `irrigation_mode` text sensor to reflect current system state
- Manual cycle pause/resume functionality
- `active_zone_time_remaining` countdown (numeric + text)
- Reset button for today's water usage
- Enhanced `irrigation_daily_summary` to include water data and pause state
