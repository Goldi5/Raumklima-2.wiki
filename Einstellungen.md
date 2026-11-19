# Einstellungen

## Allgemein

- **Bewohner** – Personen mit Ortung
- **Zone** – Wohnung
- **Abwesenheit** – „kurz weg“ / „länger weg“, Vorheizen
- **Heizsaison** – Betriebsart, Heizgrenze, Kälteeinbruch, Sommerpflege
- **Energie** – Zähler, Tarif, PV, Kosten
- **Benachrichtigungen** – Empfänger, Ruhezeiten, Aktionen
- **System & Diagnose** – Version, Diagnose, Selbsttest, **Debug-Protokoll**

## Räume

Pro Raum:

- **Thermostat & Fühler** – Haupt-Thermostat, weitere Thermostate, Temperatur, Feuchte, CO₂
- **Fenster** – Kontakte, Verzögerung
- **Kalibrierung** – Offset, Sollwert-Ausgleich, Hysterese
- **Zeitplan** – Zeitfenster
- **Verschattung** – Rollläden bei Sonne/Nacht
- **Fußbodenheizung** – Vorlauf/Rücklauf, Band, Takt

## Debug-Protokoll

In **System & Diagnose** gibt es den Schalter **„Debug-Protokoll“**, Standard **an**.

- **An:** DEBUG-Zeilen im Ringpuffer und im HA-Log
- **Aus:** kein DEBUG im HA-Log; Warnungen und Fehler bleiben im Ringpuffer, Diagnose enthält weiterhin Entscheidungs-Log, Verlauf und Ziel-History

Der Schalter ist seit 2.0.1b5 vorhanden.

## Ausführliche Referenz

[docs/de/referenz.md](https://github.com/Goldi5/Raumklima-2/blob/main/docs/de/referenz.md)