# Irrigation Controller: how to use it

Runs three irrigation zones and a pump on schedules, with rain delays, a seasonal adjustment and a flow meter for water use.

This guide covers everyday use and fixing problems. For the parts list, wiring and first install, see the [README](../README.md).

![Web page (example readings)](web-ui.png)

## Open the web page

1. Find the device's address: in Home Assistant open the device's page (**Settings → Devices & services → ESPHome**) and look at **IP Address** under Diagnostics.
2. Open `http://<IP address>` in a browser on the same network.
3. Log in with the web user name and password (`web_user` / `web_pass` in Home Assistant's `secrets.yaml`).

The top card shows the device's main readings in large tiles with short live charts. Below it, one card per group (Measurements, Alerts, Controls, Settings, Device, Diagnostics and any of the device's own groups), then **Firmware update** and **Log**, which open when you click their titles.

- The dot next to the name in the header is **green** while the page is receiving live updates and **red** when the connection drops. It reconnects by itself; reload the page if it stays red.
- Everything on the page is also on the device's page in Home Assistant, with history, so you can use either.
- If the device can't join Wi-Fi it starts its own hotspot, **Irrigation Fallback Hotspot**. Connect to it with a phone, and a page opens (or browse to `http://192.168.4.1`) where you can pick the Wi-Fi network and enter its password.

## What's on the page

| Card | What it shows |
|---|---|
| Top card | **Irrigation Status** and Water Flow Rate, Total Gallons Today and Total Gallons Used |
| **Measurements** | Irrigation Running, Flow Active, **Daily Summary**, **Next Irrigation** |
| **Water Usage** | Reset Lifetime Water, Reset Today's Water |
| **Controls** | Power Switch, rain delays, Cancel Scheduled Cycle, Pause Irrigation, Start / Cancel Manual Cycle |
| **Zones** | Zone 1–3 valves (to open one by hand) |
| **Settings** | Auto Advance, Reverse, Enable Zone 1–3, Seasonal Adjustment, Zone 1–3 Duration |
| **Schedules** | the days of the week, Enable Schedule 1–3 and their start times |
| **Device** | Status LED, Restart, Safe Mode |

## Setting a schedule

1. Under **Settings**, turn on **Enable Zone** for each zone you use and set its **Duration** (1–240 min).
2. Under **Schedules**, set up to three start times, turn on **Enable Schedule** for each, and switch on the days to water.
3. **Seasonal Adjustment** (0.5–1.5×) scales every zone's time at once: 0.8 waters 20 % less, 1.2 waters 20 % more.

At each enabled start time on an enabled day, the controller runs a full cycle: every enabled zone in order, each for *Duration × Seasonal Adjustment*, with the pump on. **Next Irrigation** shows when the next one is due.

## Day-to-day

- **Water now:** press **Start Manual Cycle**; **Cancel Manual Cycle** stops it.
- **Skip today's scheduled cycle:** turn on **Cancel Scheduled Cycle**. It resets at midnight.
- **Rain:** turn on **Rain Delay 24h** or **Rain Delay 48h**. They survive a restart and turn themselves off when the time is up. Cycles are also skipped automatically when Home Assistant forecasts rain today.
- **Pause:** **Pause Irrigation** closes the valves and freezes the timer; turning it off reopens the same zone for the time that was left.
- **Water use:** **Total Gallons Today** resets at midnight, **Total Gallons Used** is the lifetime total; both survive restarts and have reset buttons under Water Usage.

The Log says why a scheduled start was skipped (rain delay, rain forecast, cancelled for today, or a cycle already running or paused).

## Power Switch

The **Power Switch** is the first row of **Controls**. It pauses the device without unplugging it, and it remembers its setting through restarts and power cuts. Readings keep updating while it is off, so Home Assistant's history has no gaps.

Off shuts down any running or paused cycle (valves and pump off) and blocks scheduled and manual starts; Irrigation Status shows *Off*. On lets the schedules run again. A cycle that was stopped doesn't restart by itself. Your schedules, durations and days are not changed.

Use **Pause Irrigation** instead to stop a cycle for a moment and carry on where it left off.

## Device and Diagnostics

- **Restart** reboots the device. Settings are kept.
- **Safe Mode** reboots into a minimal mode that only keeps Wi-Fi and updates running. Use it when the device keeps restarting or is too busy to take an update, then install the firmware again from Home Assistant.
- **Diagnostics** shows **Status** (connected to Home Assistant), **Uptime** since the last restart, **WiFi Signal**, the board's **Internal Temperature**, **IP Address** and the firmware **Version**.
- **Log Level** in Diagnostics sets how much the **Log** card (and the ESPHome dashboard's Logs) shows: INFO after every restart. Raise it to DEBUG while you chase a problem; it goes back to INFO at the next restart. It shows only the levels built into the firmware, so to see every sensor reading, that version needs logging set to VERBOSE in its YAML.

## Updating the firmware

Install new versions from the ESPHome dashboard in Home Assistant (**Install → Wirelessly**). The **Firmware update** card on the web page can also take a `.bin` file built for this device.

If a new version doesn't start properly, the board goes back to the version it was running before (rollback), and **Version** in Diagnostics still shows the old number. Check the Version after every install.

## Troubleshooting

| Problem | What to do |
|---|---|
| A scheduled cycle didn't run | Check the Log: a rain delay, a rain forecast from Home Assistant, Cancel Scheduled Cycle, or a cycle already running or paused. Also check the day and the schedule are enabled and the Power Switch is on. |
| A zone is skipped | Its **Enable Zone** switch is off. |
| Flow shows 0 while a zone runs | Check the flow meter's cable. If the valve is open and there's still no flow, check the pump and the supply. |
| Times are off | The controller takes its time from an internet time server (Eastern time). Without internet after a restart, schedules can't run until it has the time. |
| The web page won't open | Check the device has power and that you're on the same network. In Home Assistant, **Status** off means it's offline. If it can't reach Wi-Fi it starts its fallback hotspot (see [Open the web page](#open-the-web-page)). |
| The page loads but values don't change, or the dot is red | The device takes only a few page connections at a time. Close other tabs showing it and reload. |
| **WiFi Signal** is below about −75 dBm, or the device drops off now and then | Move the device or its antenna, or bring the access point closer. |
| The device keeps restarting | Open the **Log** card (or **Logs** in the ESPHome dashboard) and look for the last lines before the restart. Press **Safe Mode**, then install the firmware again. |
| After an install, **Version** still shows the old number | The new firmware didn't start and the board rolled back. Look at the install log in the ESPHome dashboard, and tell whoever maintains the YAML. |
| A reading shows a dash (–) | The device has no value for it yet (just restarted, or the sensor isn't answering). Wait a minute; if it stays, see the sensor rows above. |
