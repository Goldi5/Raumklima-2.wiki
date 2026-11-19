# Installation

## Voraussetzungen

- Home Assistant **2026.5** oder neuer (Dashboard-Strategie); die Integration selbst läuft ab 2025.10
- **Marketplace** (früher HACS)
- Pro Raum: ein `climate`-Thermostat und ein Temperaturfühler
- Optional: Luftfeuchte, CO₂, Fensterkontakte
- Für Abwesenheit: Personen mit Handy-Ortung und eine Zone

## Installation

1. **Marketplace** → ⋮ → **Benutzerdefinierte Repositories**
2. `https://github.com/Goldi5/Raumklima-2`, Kategorie **Integration**
3. **Raumklima** herunterladen
4. Home Assistant neu starten

## Erster Raum

**Einstellungen → Geräte & Dienste → Integration hinzufügen → Raumklima**

1. **Thermostat** wählen
2. **Fühler & Fenster** prüfen
3. **Raumtyp** und optional Wunschtemperatur
4. Nur beim ersten Raum: **Bewohner, Zone, Empfänger, Wetter, Bauart**

Danach gibt es einen zweiten Eintrag **Allgemein** für die ganze Wohnung.

> Vorher am Thermostat eigene Zeitpläne, Fenstererkennung und Boost/Automatik ausschalten und alte Automationen für dasselbe Thermostat deaktivieren.

## Mehrere Thermostate im Raum

Beim Einrichten das erste Thermostat als Haupt-Thermostat wählen, die übrigen unter **Weitere Thermostate im Raum**. Sie bekommen dieselben Befehle, jeweils mit eigener Prüfung und eigenem Korrekturwert.

## Dashboard

**Einstellungen → Dashboards → Dashboard hinzufügen → Raumklima**. Die Ansichten *Räume, Energie, Verlauf & Lernen, Bericht, Protokoll, Einstellungen* werden automatisch aufgebaut.

Bestehendes Dashboard umstellen:

```yaml
strategy:
  type: custom:raumklima
```

## Update / Beta

**Marketplace → Raumklima → Neu herunterladen**. Beta-Versionen: **Beta-Versionen anzeigen** einschalten. Danach Home Assistant neu starten.

## Ausführliche Anleitung

[docs/de/installation.md](https://github.com/Goldi5/Raumklima-2/blob/main/docs/de/installation.md)