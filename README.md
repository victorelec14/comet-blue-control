# Comet Blue Control

Read and set Eurotronic Comet Blue radiator thermostats over Bluetooth, from your browser. No account, no server.

**Open it: <https://victorelec14.github.io/comet-blue-control/>**

![The panel in light and dark mode, with sample data](docs/screenshot.png)

## What it does

- Shows the room temperature, battery, warnings and clock.
- Sets the target temperature with a slider. In automatic mode it lasts until the next schedule change.
- Changes the comfort and economy temperatures, the offset, open-window detection, manual or automatic mode, child lock and screen time.
- Edits the weekly schedule, up to four periods a day, and copies a day to others.
- Adds, changes and clears up to eight holidays.
- Handles several thermostats, one at a time. You can give each one a name, which is kept in your browser.

After each change it reads the thermostat again and tells you if the change was not kept.

## How to use it

1. Open the page in Chrome or Edge, on Android or a computer. Safari, Firefox and browsers on iPhone don't support Web Bluetooth.
2. Stand close to the thermostat, enter its PIN and press **Add thermostat**. **The default PIN is `0000`.** Some guides write it as `000000`; it is the same number.
3. Choose **Comet Blue** in the list.

To install it as an app, press **Install app**, or use your browser's menu. The app opens without internet.

Don't read the thermostat over and over. [Another project](https://github.com/danielgohlke/cometblue-control) reports that this can freeze it until you take the batteries out.

## About the thermostat

|              |                                                                                            |
| ------------ | ------------------------------------------------------------------------------------------ |
| Maker        | [EUROtronic Technology GmbH](https://eurotronic.org/), Germany                             |
| Type         | Radiator thermostat with Bluetooth Low Energy                                              |
| Default PIN  | `0000`                                                                                     |
| Also sold as | Sygonix HT100 BT, Xavax (Hama), Silvercrest RT2000BT                                       |
| Manual       | [Comet Blue manual](https://www.manualslib.com/manual/1411976/Eurotronic-Comet-Blue.html)  |
| Official app | [EUROprog 2](https://play.google.com/store/apps/details?id=com.delan.app.germanybluetooth) |

The official app downloads firmware updates from `eurotronic.org/SUOTA/`, but those files were no longer available in December 2026. This page doesn't update firmware.

## Supported models

| Model                                                      | Status                                                                                                                                    |
| ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Comet Blue, firmware `COBL0126`, software `0.0.6-sygonix1` | Reading and setting the target work with a real one, in Chrome on Windows. The other changes were only checked with simulated thermostats |
| Sygonix HT100 BT, Xavax (Hama), Silvercrest RT2000BT       | Not tested. Other projects report the same protocol                                                                                       |

Some thermostats don't report their battery level (`FF`, or `00` without a low-battery warning). The low-battery warning is separate.

Android has not been tested yet.

## Technical details

Service `47e9ee00-47e9-11e4-8939-164230d1df67`. The characteristics share that UUID with a different second pair of digits:

| ID            | Content                                                                                         |
| ------------- | ----------------------------------------------------------------------------------------------- |
| `ee30`        | PIN, uint32. Write it first on every connection                                                 |
| `ee01`        | Clock: minute, hour, day, month, year − 2000                                                    |
| `ee10`–`ee16` | Schedule, Monday to Sunday: four start and end pairs in steps of 10 minutes. `FF` is unused     |
| `ee20`–`ee27` | Holidays: hour, day, month and year of the start and the end, then °C × 2                       |
| `ee2a`        | Status, 3 bytes: `0x01` manual mode, `0x80` child lock, `0x800` low battery                     |
| `ee2b`        | Current, target, economy, comfort and offset (int8, °C × 2), window sensitivity, window minutes |
| `ee2c`        | Battery in percent. `FF` is unknown                                                             |
| `ee2e`        | Screen time in seconds                                                                          |

- Numbers are little endian.
- When writing `ee2b`, `80` leaves a value as it is, but always send the real target and offset. Home Assistant warns that the thermostat switches off without the target.
- A target of 7.5 °C closes the valve and 28.5 °C opens it fully.
- After disconnecting, the thermostat can take some seconds to accept a new connection. The page tries up to four times.
- Schedule periods that start at 00:00 are ignored, so the page uses 00:10 as the earliest start.

## Credits

Protocol details come from these projects:

- [Torsten Tränkner](https://www.torsten-traenkner.de/wissen/smarthome/heizung.php)
- [im-0/cometblue](https://github.com/im-0/cometblue) and [xrucka/cometblue](https://github.com/xrucka/cometblue)
- [rikroe/eurotronic-cometblue](https://github.com/rikroe/eurotronic-cometblue) and the [Home Assistant integration](https://www.home-assistant.io/integrations/eurotronic_cometblue/)
- [danielgohlke/cometblue-control](https://github.com/danielgohlke/cometblue-control)
- [krejcipetr/sh-heating](https://github.com/krejcipetr/sh-heating)

Not affiliated with EUROtronic, Conrad, Hama or Lidl.
