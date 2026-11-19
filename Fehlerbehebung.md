# Fehlerbehebung

## Raum heizt nicht

Status-Sensor ansehen:

- **Heizpause** – draußen zu mild → „Heute heizen“ oder Betriebsart „Immer heizen“
- **Abgesenkt** – niemand gilt als zu Hause → Bewohner/Zone prüfen oder hochdrehen
- **Fenster offen** – Kontakt prüfen
- **Thermostat reagiert nicht** – Funk, Batterie, VPN prüfen

## Ventil steht dauerhaft offen

Bei Tuya TRV602Z bedeutet Preset „on“: Ventil offen. Raumklima nutzt automatisch „eco“. Unter *Raum → Erweitert → Einschalten mit* sollte „Automatisch“ oder „eco“ stehen.

## Abwesenheit erkennt mich falsch

Raumklima ignoriert unmögliche Sprünge und ungenaue Ortungen. Prüfe das Attribut `persons` von *Anwesenheit*. Für Besuch gibt es **Gäste da**.

## Thermostat zeigt 26 °C, Ziel ist 22 °C

Das kann ein Geräte-/Preset-Problem sein: Das Thermostat hält einen alten hohen Wert, Raumklima schreibt den Sollwert, das Gerät springt zurück. Seit 2.0.1b4 verhindert der **Sollwert-Guard**, dass Raumklima einen Wert mehr als 2 K über dem Erwarteten immer wieder sendet. Bitte Zeitprogramm, Comfort-Temperatur und Boost am Gerät prüfen und eine neue Diagnose anhängen.

## Karte sieht alt aus

Seite neu laden. In der App: *Einstellungen → Companion App → Frontend-Cache zurücksetzen*.

## Einstellungen nicht bearbeitbar

Nur Administratoren dürfen ändern. Andere sehen „Nur Ansicht“.

## Diagnose

* Einstellungen → Geräte & Dienste → Raumklima → Raum oder Allgemein → ⋮ → **Diagnose herunterladen**
* Oder oben rechts in der Einstellungen-Karte **Diagnose**
* Details: [[Diagnose]]

## Ausführliche Hilfe

[docs/de/fehlerbehebung.md](https://github.com/Goldi5/Raumklima-2/blob/main/docs/de/fehlerbehebung.md)