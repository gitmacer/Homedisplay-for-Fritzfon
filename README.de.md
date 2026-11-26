# Homedisplay for FRITZ!Fon

![Demo](https://github.com/gitmacer/Homedisplay-for-Fritzfon/raw/main/Demo-Images/Demo.jpg)

Solar-, Energie- und Smart-Home-Daten mit Node-RED auf dem FRITZ!Fon anzeigen.

[English](README.md)

## Funktionen

- **Solar image:** Energieflüsse, Batterie, Auto, Wärmepumpe, automatische Berechnungen und Umrechnung von Energie in Kosten.
- **Smart-home image:** Eigene Icons, bis zu drei Werte pro Icon, individuelle Einheiten, Beschriftungen und Statusanzeigen.

## Kurzanleitung

1. [Node-RED image tools](https://flows.nodered.org/node/node-red-contrib-image-tools) installieren.
2. Gewünschten Flow unter [Releases](https://github.com/gitmacer/Homedisplay-for-Fritzfon/releases) herunterladen und importieren.
3. `http in`-Node mit eindeutigem URL-Pfad hinzufügen.
4. Datenquelle verbinden, Eingangsvariablen zuordnen, Image-Node konfigurieren und Flow übernehmen.
5. In der FRITZ!Box unter **Telefonie → Telefoniegeräte → Live-Bilder** ein Live-Bild mit IP-Adresse des Node-RED-Servers und URL-Pfad hinzufügen. Abrufintervall einstellen (z. B. 1 Sekunde).
6. Am FRITZ!Fon unter **Menü → Heimnetz → Live-Bild** öffnen. Optional zu Favoriten hinzufügen.

## Datenquellen

### FRITZ!DECT 200/210

1. Gerät anmelden und FRITZ!Box-Benutzer mit ausschließlich Smart-Home-Rechten erstellen.
2. AIN ohne Leerzeichen kopieren und `node-red-contrib-fritzapi` installieren.
3. `msg.ain` auf die AIN setzen.
4. Für Solar image: Outlet-Node mit Zugangsdaten und `getSwitchPower` konfigurieren, `msg.payload` auf `msg.solar` setzen.
5. Für Smart-home image: [DECT-Subflow](dect-200-210.json) importieren, Zugangsdaten konfigurieren und Ausgaben den gewünschten Icon-Variablen zuordnen.

### InfluxDB

InfluxDB-Nodes installieren, `influxdb in`-Node hinzufügen und Server sowie Abfrage konfigurieren.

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

Ergebnispfad mit einem Debug-Node ermitteln und per Change-Node der Anzeigevariable zuordnen (z. B. `msg.value11`).

- InfluxDB 1.x: `msg.payload[0].last_value`
- InfluxDB 2.x: `msg.payload[0]._value`

## Eingangsvariablen

### Solar image

Werte akzeptieren Strings oder Zahlen. Für Berechnungen und Umrechnungen Zahlen verwenden. Ohne `msg.info` werden Datum und Uhrzeit angezeigt.

| Var-Name              | Beschreibung                              | Datentyp                                                        | Info                                        |
| --------------------- | ----------------------------------------- | --------------------------------------------------------------- | ------------------------------------------- |
| msg.info              | Obere Leiste                              | String                                                          | Wenn nicht gesetzt Datum/Uhr wird angezeigt |
| msg.house             | Haus                                      | String / Number  | Wenn nicht gesetzt wird errechnet           |
| msg.toHouse           | Solar zu Haus                             | String / Number  | Wenn nicht gesetzt wird errechnet           |
| msg.solar             | Solar                                     | String / Number  |                                             |
| msg.solarPercent      | Solar-Prozent                             | String / Number  | Wenn nicht gesetzt wird errechnet           |
| msg.fromGrid          | Vom Stromnetz                             | String / Number  |                                             |
| msg.toGrid            | Zum Stromnetz                             | String / Number  |                                             |
| msg.car               | Zum Auto                                  | String / Number  |                                             |
| msg.carPercent        | Auto-Prozent                              | String / Number  |                                             |
| msg.heatPump          | Zur Wärmepumpe                            | String / Number  |                                             |
| msg.fromBattery       | Von der Batterie                          | String / Number  |                                             |
| msg.toBattery         | Zu der Batterie                           | String / Number  |                                             |
| msg.batteryPercent    | Batterie-Prozent                          | String / Number  |                                             |
| msg.(var name)Unit    | In-Einheit                                | String: "", W, kW, Wmin, Wh, kWh, MWh, € oder T€                | Beispiel: msg.houseUnit = "kWh"             |
| msg.(var name)OutUnit | Anzeige-Einheit                           | String: "", W, kW, kWh, MWh, € oder T€                          | Beispiel: msg.houseOutUnit = "kWh"          |
| msg.solarMax          | Max-Wert um msg.solarPercent auszurechnen | Number (Einheit W)                                              |                                             |
| msg.label             | Beschriftung                              | String                                                          |                                             |

### Smart-home image

`X` = Icon-Nummer; `XX` = Icon- und Zeilennummer (z. B. `msg.value12` für Icon 1, Zeile 2).

| Var-Name             | Beschreibung                                              | Datentyp                                                          | Info                                        |
| -------------------- | --------------------------------------------------------- | ----------------------------------------------------------------- | ------------------------------------------- |
| msg.info             | Obere Leiste                                              | String                                                            | Wenn nicht gesetzt Datum/Uhr wird angezeigt |
| msg.valueXX          | Wert                                                      | String / Number    |                                             |
| msg.negativeValueXX  | Wird abgezogen nutzlich wenn z.B. Netz zu/aus getrennt ist | Number                                                            |                                             |
| msg.unitXX           | Einheit                                                   | String: "", W, kW, Wmin, Wh, kWh, MWh, €, T€, 0-1%, °C, °F oder K | Beispiel: msg.unit11 = "kWh"                |
| msg.outUnitXX        | Anzeige-Einheit                                           | String: "", W, kW, kWh, MWh, €, T€, %, °C, °F oder K              | Beispiel: msg.outUnit11 = "kWh"             |
| msg.labelX           | Beschriftung                                              | String                                                            | Beispiel: msg.label1 = "TV"                 |
| msg.headlineX        | Überschrift                                               | String                                                            | Beispiel: msg.headline2 = "Steckdosen"      |
| msg.circleX          | Bunter-Kreis                                              | String: blue, green, grey, orange, red, white oder yellow         | Beispiel: msg.circle1 = "green"             |
| msg.miniIconX        | Mini-Icon                                                 | String: battery, batteryX, batteryFlash, happy, sceptic, sad, warn, signal, signalNoConnection oder signal0 bis signal4 | |
| msg.miniIconXPercent | Batterie/Signal Prozent                                   | Number: 0-100                                                     |                                             |
| msg.miniIconXDBm     | Signalstärke                                              | Number: -100-0                                                    |                                             |
| msg.miniIconXColor   | Batteriefarbe                                            | String: red, orange, yellow, greenYellow oder green               |                                             |
| msg.roundModeXX      | Rundungsmodus                                             | String: "", Round oder To fixed                                   |                                             |
| msg.decimalsXX       | Kommastellen                                              | Number: -1-∞                                                      | -1 für Standart                             |
| msg.customIconX      | Eigenes Icon                                              | String file path, URL or base64 string                            |                                             |
| msg.customIcon       | Wenn msg.customIconX nicht übergeben wird                 | String file path, URL or base64 string                            |                                             |

[Bild zu Base64 konvertieren](https://base64.guru/converter/encode/file)

## Donationware & Support

Ausprobieren ist kostenlos. Bei Nutzung wird eine Spende in selbst gewählter Höhe erwartet.

[PayPal](https://www.paypal.com/donate/?hosted_button_id=2W63LVJLPV678) · [Issues](https://github.com/gitmacer/Homedisplay-for-Fritzfon/issues) · [Discord](https://discord.gg/BhDSDgXvtD)

Gefällt dir das Projekt? Vergib einen GitHub-Stern. Der Verkauf der Software ohne meine Erlaubnis ist nicht gestattet.
