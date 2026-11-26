# Homedisplay for FRITZ!Fon

![Demo](https://github.com/gitmacer/Homedisplay-for-Fritzfon/raw/main/Demo-Images/Demo.jpg)

Display solar, energy and smart-home data on your FRITZ!Fon using Node-RED.

[Deutsch](README.de.md)

## Features

- **Solar image:** Energy flows, battery, EV, heat pump, automatic calculations and energy-to-cost conversion.
- **Smart-home image:** Custom icons, up to three values per icon, individual units, labels and status indicators.

## Quick setup

1. Install [Node-RED image tools](https://flows.nodered.org/node/node-red-contrib-image-tools).
2. Download and import the desired flow from [Releases](https://github.com/gitmacer/Homedisplay-for-Fritzfon/releases).
3. Add an `http in` node with a unique URL path.
4. Connect your data source, map the values to the input variables, configure the image node and deploy.
5. In the FRITZ!Box, open **Telephony → Telephony Devices → Live Images** and add a live image using the Node-RED server IP and URL path. Set the refresh interval (e.g. 1 second).
6. Open **Menu → Home Network → Live Image** on your FRITZ!Fon. Optionally add it to favourites.

## Data sources

### FRITZ!DECT 200/210

1. Register the device and create a FRITZ!Box user with Smart Home permissions only.
2. Copy the device AIN without spaces and install `node-red-contrib-fritzapi`.
3. Set `msg.ain` to the AIN.
4. For Solar image: configure an outlet node with your credentials and `getSwitchPower`, then map `msg.payload` to `msg.solar`.
5. For Smart-home image: import [the DECT subflow](dect-200-210.json), configure credentials and map its output to the desired icon variables.

### InfluxDB

Install the InfluxDB nodes, add an `influxdb in` node and configure the server and query.

**InfluxDB 1.x (InfluxQL)**
```sql
SELECT last(*) FROM "Measurement";
```

**InfluxDB 2.x (Flux)**
```flux
from(bucket: "bucket")
  |> range(start: -1d)
  |> filter(fn: (r) => r._measurement == "Measurement")
  |> last()
```

Use a debug node to identify the result path and a change node to map it to the display variable (e.g. `msg.value11`).

- InfluxDB 1.x: `msg.payload[0].last_value`
- InfluxDB 2.x: `msg.payload[0]._value`

## Input variables

### Solar image

Values accept strings or numbers. Use numbers for calculations and conversions. Date and time are shown if `msg.info` is omitted.

| Var-name              | Description                             | Data-type                                                      | Info                                        |
| --------------------- | --------------------------------------- | -------------------------------------------------------------- | ------------------------------------------- |
| msg.info              | Top bar                                 | String                                                         | If not provided date and time will be shown |
| msg.house             | house                                   | String / Number  | If not provided will get calculated         |
| msg.toHouse           | Solar to House                          | String / Number  | If not provided will get calculated         |
| msg.solar             | Solar                                   | String / Number  |                                             |
| msg.solarPercent      | Solar percent                           | String / Number  | If not provided will get calculated         |
| msg.fromGrid          | From grid                               | String / Number  |                                             |
| msg.toGrid            | To grid                                 | String / Number  |                                             |
| msg.car               | To car                                  | String / Number  |                                             |
| msg.carPercent        | Car percent                             | String / Number  |                                             |
| msg.heatPump          | To heatpump                             | String / Number  |                                             |
| msg.fromBattery       | From battery                            | String / Number  |                                             |
| msg.toBattery         | To battery                              | String / Number  |                                             |
| msg.batteryPercent    | Battery percent                         | String / Number  |                                             |
| msg.(var name)Unit    | Input-Unit                              | String: "", W, kW, Wmin, Wh, kWh, MWh, € or T€                  | Example: msg.houseUnit = "kWh"              |
| msg.(var name)OutUnit | Shown-Unit                              | String: "", W, kW, kWh, MWh, € or T€                           | Example: msg.houseOutUnit = "kWh"           |
| msg.solarMax          | Max Value to calculate msg.solarPercent | Number (Unit W)                                                |                                             |
| msg.label             | Label                                   | String                                                         |                                             |

### Smart-home image

`X` = icon number; `XX` = icon and row number (e.g. `msg.value12` for icon 1, row 2).

| Var-name             | Description                                               | Data-type                                                         | Info                                        |
| -------------------- | --------------------------------------------------------- | ----------------------------------------------------------------- | ------------------------------------------- |
| msg.info             | Top bar                                                   | String                                                            | If not provided date and time will be shown |
| msg.valueXX          | Value                                                     | String / Number       |                                             |
| msg.negativeValueXX  | Value to subtract     | Number                                                            |                                             |
| msg.unitXX           | Input unit                                                | String: "", W, kW, Wmin, Wh, kWh, MWh, €, T€, 0-1%, °C, °F or K   | Example: msg.unit11 = "kWh"                 |
| msg.outUnitXX        | Shown unit                                                | String: "", W, kW, kWh, MWh, €, T€, %, °C, °F or K                | Example: msg.outUnit11 = "kWh"              |
| msg.labelX           | Label                                                     | String                                                            | Example: msg.label1 = "TV"                  |
| msg.headlineX        | Headline                                                  | String                                                            | Example: msg.headline2 = "Steckdosen"       |
| msg.circleX          | colored-circle                                            | String: blue, green, grey, orange, red, white or yellow         | Example: msg.circle1 = "green"              |
| msg.miniIconX        | mini icon                                                 | String: battery, batteryX, batteryFlash, happy, sceptic, sad, warn, signal, signalNoConnection or signal0 to signal4 | |
| msg.miniIconXPercent | Battery and signal percent                                | Number: 0-100                                                     |                                             |
| msg.miniIconXDBm     | signal strength                                           | Number: -100-0                                                    |                                             |
| msg.miniIconXColor   | Battery color                                            | String: red, orange, yellow, greenYellow or green                 |                                             |
| msg.roundModeXX      | Rounding mode                                             | String: "", Round or To fixed                                   |                                             |
| msg.decimalsXX       | Decimals                                                  | Number: -1-∞                                                      | -1 for standard                             |
| msg.customIconX      | Custom Icon                                               | String file path, URL or base64 string                            |                                             |
| msg.customIcon       | Used if msg.customIconX isn't provided                    | String file path, URL or base64 string                            |                                             |

[Image to Base64 converter](https://base64.guru/converter/encode/file)

## Donationware & support

Try before paying. If you use this software, a donation of your choice is expected.

[PayPal](https://www.paypal.com/donate/?hosted_button_id=2W63LVJLPV678) · [Issues](https://github.com/gitmacer/Homedisplay-for-Fritzfon/issues) · [Discord](https://discord.gg/BhDSDgXvtD)

Like the project? Give it a GitHub star. Selling this software without my permission is not allowed.
