# Diagnose

## Datei herunterladen

**Einstellungen → Geräte & Dienste → Raumklima → Raum oder Allgemein → ⋮ → Diagnose herunterladen**

Alternativ oben rechts in der Einstellungen-Karte **Diagnose**.

Die Datei enthält keine Zugangsdaten oder E-Mail-Adressen.

## Inhalt

- **Konfiguration** – Optionen der Wohnung und Räume
- **Entitäten** – Zustände und Attribute
- **Entscheidungs-Log** – z. B. „Thermostat: Sollwert 21,5 °C“, „Heizbetrieb“, „Wunschtemperatur“
- **Verlauf** – letzte 24 h
- **Raumkurve** – Ist, Ziel, Geräte-Sollwert, Ventil, Zustand
- **Ziel-History** – letzte Sollwert-Wechsel mit Zeit, Sollwert, Plan-Ziel, Erwartwert, Grund und „blockiert“
- **Debug-Zeilen** – nur wenn **Debug-Protokoll** an ist

## Debug-Protokoll

Seit 2.0.1b5: **System & Diagnose → Debug-Protokoll**, Standard an.

- **An:** DEBUG-Zeilen im HA-Log und im Ringpuffer
- **Aus:** kein DEBUG im HA-Log; Warnungen/Fehler bleiben, Entscheidungs-Log und Ziel-History bleiben ebenfalls

## Ziel-History

Seit 2.0.1b4. Pro Raum sieht man:

```json
{
  "t": "2026-11-19T18:34:03+00:00",
  "setpoint": 26.0,
  "target": 22.0,
  "expected": 22.0,
  "reason": "normal",
  "blocked": true
}
```

Damit ist nachvollziehbar, ob Raumklima einen unplausiblen Wert gar nicht erst gesendet hat.

## Für Fehlerberichte

Bitte immer die **JSON**, nicht den Log, anhängen und den Zeitpunkt des Fehlers nennen.