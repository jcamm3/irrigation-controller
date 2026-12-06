# Irrigation Controller

## Overview

An ESPHome-powered irrigation controller with:
- 3 irrigation zones (independent runtime + day scheduling)
- Manual + scheduled cycle control
- Seasonal adjustment scaling
- Real-time countdown & mode reporting
- Pulse-based water usage tracking (flow rate, daily, total)
- Rain delay support (manual + OpenWeatherMap forecast)

## Key Features

- 🌧️ Forecast-based Rain Delay via OWM
- 🕒 Multi-time Daily Schedule per Zone
- 💧 Water Flow Metering (gallons/min, daily, lifetime)
- 📊 Daily Irrigation Summary Text Sensor
- 🟡 Manual Cycle Controls + Pause/Resume
- 📡 Web + OTA + Home Assistant Integration

## Setup

1. Flash `irrigation.yaml` to LilyGO T-Relay board.
2. Ensure OpenWeatherMap integration is available in Home Assistant.
3. Install `rain_forecast_openweathermap.yaml` package.
4. Calibrate flow sensor (pulses/gal) as needed.
5. Optional: Add Lovelace dashboard cards for summary and water graphing.

## Secrets

Add these to your ESPHome `secrets.yaml` (nothing sensitive lives in this repo):

```yaml
wifi_ssid: "YourSSID"
wifi_password: "YourWiFiPassword"
api_encryption_key: "base64 key from https://esphome.io/components/api/"   # also used for OTA
wifi_ap_password: "fallback-hotspot-password"
web_user: "admin"
web_pass: "web-ui-password"
irrigation_ota_password: "current-ota-password"  # first migration install only
```

**Moving an existing device to OTA encryption (ESPHome 2026.9+):** the first
install as shipped still answers the old firmware's OTA password. After it
succeeds, delete `allow_plaintext_upload` (and `password`, if present) from the
`ota:` block and install once more. Home Assistant will then ask for the new
API key.

## Version History

See `CHANGELOG.md` for details.
