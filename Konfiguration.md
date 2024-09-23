# Konfiguration über Umgebungsvariablen

SOLECTRUS wird über Umgebungsvariablen konfiguriert. Diese stehen in der Datei `.env` im gleichen Verzeichnis wie die `compose.yml`. Jeder Container hat seine eigenen Variablen.

Es ist zu beachten, dass die Umgebungsvariablen nicht nur in der `.env` definiert werden, sondern auch in der `compose.yml` aufgeführt werden (als Auflistung im Abschnitt `environment` des Services `app`). Andernfalls sind sie in der App nicht erreichbar.

Nach einer Bearbeitung von `.env` oder `compose.yml` müssen die Container neu erstellt werden, um die Änderungen zu übernehmen. Dies geschieht mit dem Befehl `docker compose up -d` (bei älteren Docker-Versionen `docker-compose up -d`, also mit Bindestrich).

Es folgt eine Auflistung der verfügbaren Umgebungsvariablen. Diese gilt für Version **0.15.0** und neuer.

## Allgemeine Einstellungen

- `APP_HOST`

  Host der Anwendung. Darf eine IP-Adresse (z.B. `192.168.123.45`) oder eine Domain (z.B. `solectrus.example.com`) sein. Darf **kein** `http://` oder `https://` enthalten!

- `FORCE_SSL` (standardmäßig `false`)

  Gibt an, ob die App automatisch auf `HTTPS` umleiten soll. Standardwert ist `false`. Dieser Wert darf nur dann auf `true` gesetzt werden, wenn man eine eigene Domain mit Reverse-Proxy und SSL-Zertifikat verwendet! In 95 % aller Fälle bleibt es also bei `false`.

- `ADMIN_PASSWORD`

  Zugangspasswort für den Administrator. Nur der Admin kann sich über die Web-Oberfläche anmelden und dort einige Einstellungen vornehmen (z.B. Bearbeiten von Strompreisen)

- `TZ` (standardmäßig `Europe/Berlin`)

  Zeitzone gemäß [Liste](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) für die Darstellung und Berücksichtigung von Uhrzeiten. Wichtig für die korrekte Darstellung von Diagrammen und Statistiken.

- `INSTALLATION_DATE`

  Datum der Installation der PV-Anlage (wann die ersten Erträge erzielt wurden). Regelt die Navigation in der Web-Oberfläche.

- `CO2_EMISSION_FACTOR` (standardmäßig `401` g/kWh, ab Version `0.15.1` verfügbar)

  Faktor zur Berechnung der CO₂-Emission aus der PV-Erzeugung. Angabe in g/kWh. 

## Zugriff auf InfluxDB

- `INFLUX_HOST`

  Hostname des InfluxDB-Servers. Im Normalfall, wenn InfluxDB im gleichen Docker-Netzwerk läuft, ist das der Name des Containers (z.B. `influxdb`). Es kann aber auch ein externer InfluxDB-Server sein, z.B. `influxdb.example.com`.

- `INFLUX_SCHEMA` (standardmäßig `http`)

  Schema für die Verbindung zu InfluxDB. Bei Verwendung einer externen InfluxDB, die über TLS abgesichert ist, muss dieser Wert auf `https` gesetzt werden.

- `INFLUX_PORT` (standardmäßig `8086`)

  Port für die Verbindung zu InfluxDB. Bei Verwendung einer externen InfluxDB könnte eine Anpassung erforderlich sein, z.B. auf `443`.

- `INFLUX_ORG`

  Organisation in InfluxDB, in der die Daten gespeichert werden.

- `INFLUX_BUCKET`

  Bucket in InfluxDB, in der die Daten gespeichert werden.

- `INFLUX_TOKEN`

  Token für den Zugriff auf InfluxDB. Dieser Token muss in InfluxDB erstellt werden und die Berechtigung haben, Daten aus dem angegebenen Bucket zu **lesen** (kein Schreibzugriff erforderlich).

- `INFLUX_POLL_INTERVAL` (standardmäßig `5`)

  Intervall in Sekunden, in dem die App die Daten von InfluxDB abfragt und die Darstellung im Browser aktualisiert. Wenn der Werte zu klein ist (d.h. wenn Messwerte gar nicht so schnell in die InfluxDB gelangen), kommt es zur Fehlermeldung "Keine Verbindung" in der Web-Oberfläche.

## Sensor-Konfiguration

**Diese Einstellungen sind erst ab v0.15 verfügbar**.

In InfluxDB werden die Messwerte in Form von Zeitreihen gespeichert. Jeder Messwert gehört zu einem "Measurement" und einem "Field". SOLECTRUS abstrahiert davon und definierten Sensoren. Über Umgebungsvariablen wird definiert, wo in der InfluxDB die Messwerte zu finden sind.

Ein Sensor wird durch einen Namen identifiziert und einem "Measurement" und einem "Field" in InfluxDB zugeordnet. Die Umgebungsvariable gibt die Zuordnung mit einem Doppelpunkt getrennt an. Wenn beispielsweise die PV-Erzeugung im Measurement "SENEC" und dort im Field "inverter_power" erfolgt, sieht der Eintrag wie folgt aus:

```env
INFLUX_SENSOR_INVERTER_POWER=SENEC:inverter_power
```

Jeder Sensor muss definiert werden, um keine Warnung im Protokoll zu provozieren. Wenn für einen Sensor keine Werte zur Verfügung stehen (weil man z.B. keine Wärmepumpe hat), muss der Sensor "leer" definiert werden, und zwar so:

```env
INFLUX_SENSOR_HEATPUMP_POWER=
```

### Verfügbare Sensoren

- `INFLUX_SENSOR_INVERTER_POWER`

  PV-Erzeugung (Leistung des Wechselrichters) in Watt

- `INFLUX_SENSOR_HOUSE_POWER`

  Hausverbrauch in Watt

- `INFLUX_SENSOR_GRID_IMPORT_POWER`

  Strombezug aus dem Netz in Watt

- `INFLUX_SENSOR_GRID_EXPORT_POWER`

  Stromabgabe ins Netz (Einspeisung) in Watt

- `INFLUX_SENSOR_BATTERY_CHARGING_POWER`

  Ladeleistung des Batteriespeichers in Watt

- `INFLUX_SENSOR_BATTERY_DISCHARGING_POWER`

  Entladeleistung des Batteriespeichers in Watt

- `INFLUX_SENSOR_BATTERY_SOC`

  Ladestand des Batteriespeichers in Prozent

- `INFLUX_SENSOR_WALLBOX_POWER`

  Ladeleistung der Wallbox (E-Auto) in Watt

- `INFLUX_SENSOR_CASE_TEMP`

  Gehäuse-Temperatur des Wechselrichters (oder Stromspeichers) in °C

- `INFLUX_SENSOR_INVERTER_POWER_FORECAST`

  Prognostizierte PV-Erzeugung in Watt

- `INFLUX_SENSOR_SYSTEM_STATUS`

  Systemstatus (z.B. Fehlermeldungen) als Text

- `INFLUX_SENSOR_SYSTEM_STATUS_OK`

  Kennzeichnung, ob der Systemstatus als "in Ordnung" aufgefasst werden soll (Darstellung als grüner Punkt) oder nicht (orangefarbener Punkt)

- `INFLUX_SENSOR_GRID_EXPORT_LIMIT`

  Einspeiseleistungsbegrenzung in Prozent

- `INFLUX_SENSOR_HEATPUMP_POWER`

  Leistung der Wärmepumpe in Watt

- `INFLUX_SENSOR_WALLBOX_CAR_CONNECTED` (ab Version 0.17)

  Verbindungsstatus des E-Auto (True/False)

- `INFLUX_SENSOR_CAR_BATTERY_SOC` (ab Version 0.17)

  Ladestand des E-Autos in Prozent

### Automatische Konfiguration / Fallback

Wenn ein Sensor nicht definiert ist (z.B. weil die SOLECTRUS-Installation mit `v0.14.5` oder früher erfolgt ist), dann versucht SOLECTRUS, die Konfiguration automatisch zu vermittelt. Hierzu werden die früheren (und mittlerweile veralteten) Umgebungsvariablen `INFLUX_MEASUREMENT_PV` und `INFLUX_MEASUREMENT_FORECAST` verwendet.

Im Docker-Protokoll finden sich dann Hinweise, welche Konfiguration vorgenommen wurde und wie man diese explizit in die `.env` schreiben kann. Diese sollte bei Gelegenheit gemacht werden, da zukünftige Versionen von SOLECTRUS die alte Konfiguration möglicherweise nicht mehr unterstützen werden.

### Erweiterte Sensor-Einstellungen

- `INFLUX_EXCLUDE_FROM_HOUSE_POWER` (optional)

Da der Hausverbrauch möglicherweise die Leistung von Wärmepumpe und/oder die Wallbox enthält, können Letztere aus dem Hausverbrauch herausgerechnet werden, um eine doppelte Zählung zu verhindern. Hierzu wird eine Liste von Sensoren angegeben, die aus dem Hausverbrauch ausgeschlossen werden sollen:

```env
INFLUX_EXCLUDE_FROM_HOUSE_POWER=HEATPUMP_POWER,WALLBOX_POWER
```

Die Angabe erfolgt als Komma-separierte Liste von Sensor-Namen.

## Erweiterte Einstellungen

- `LOCKUP_CODEWORD` (optional)

  Codewort für die Sperrung der Web-Oberfläche. Wenn dieses Codewort gesetzt ist, lässt sich die Web-Oberfläche nur mit diesem Codewort entsperren. Wenn das Codewort leer ist, gibt es keine Sperrung.

- `FRAME_ANCESTORS`(optional)

  Um die Einbettung der Web-Oberfläche in eine andere Webseite (per `iframe`) zu erlauben, kann hier die URL der übergeordneten Webseite angegeben werden. Beispiel: `https://example.com`. Standardmäßig erlaubt SOLECTRUS keine Einbettung.

## Veraltete Angaben

Frühere Versionen von SOLECTRUS haben folgende Umgebungsvariablen verwendet, die mittlerweile veraltet sind und gefahrlos entfernt werden können:

- `INFLUX_MEASUREMENT_PV` (ersetzt durch neue Sensor-Konfiguration)
- `INFLUX_MEASUREMENT_FORECAST` (ersetzt durch neue Sensor-Konfiguration)
- `ELECTRICITY_PRICE` (Strompreise, wird jetzt in der Web-Oberfläche konfiguriert)
- `FEED_IN_TARIFF` (Einspeisevergütung, wird jetzt in der Web-Oberfläche konfiguriert)
