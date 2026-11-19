# Geräte & Thermostate

## Voraussetzung

Raumklima steuert jedes Heizkörperthermostat, das in Home Assistant als `climate`-Entität erscheint und dessen Temperatur einstellbar ist – Zigbee, Z-Wave, WLAN, Bluetooth, Matter/Thread oder Cloud.

## Was das Gerät können sollte

| Fähigkeit | Wirkung |
|---|---|
| Temperatur einstellbar | Pflicht |
| Eigene Temperaturmessung | Besserer Abgleich |
| Offset | Korrektur direkt im Thermostat |
| Ventilstellung | Bericht, „kommt kaum hinterher“ |
| Ausschalten | Pause bei Fenster/Heizpause |

Fehlt Offset, nutzt Raumklima den **Sollwert-Ausgleich**.

## Mehrere Thermostate im Raum

Erstes Thermostat als Haupt-Thermostat, weitere unter **Weitere Thermostate im Raum**. Alle bekommen dieselben Befehle, jedes mit eigener Prüfung und eigenem Korrekturwert.

## Geprüfte Geräte

| Thermostat | Anbindung | Status |
|---|---|---|
| Tuya TRV602Z | Zigbee2MQTT | getestet |
| Moes BRT-100-TRV | Zigbee2MQTT | getestet |
| Aqara Smart Radiator E1 | Zigbee2MQTT | getestet |
| Homematic IP WTH-2 + eTRV | Homematic IP | getestet |
| Shelly TRV / BLU TRV | Shelly | noch nicht getestet |
| Sonoff TRVZB | ZHA | Erfahrungsbericht |
| Eve Thermo, Aqara, Bosch (Matter) | Matter/Thread | noch nicht getestet |
| Bosch Smart Home (SHc) | Bosch | Erfahrungsbericht |

## Wichtig

Vor dem Start am Thermostat eigene **Zeitpläne**, **Fenstererkennung** und **Boost/Automatik** ausschalten. Alte Automationen für dasselbe Thermostat deaktivieren.

## Ausführliche Liste

[docs/de/geraete.md](https://github.com/Goldi5/Raumklima-2/blob/main/docs/de/geraete.md)