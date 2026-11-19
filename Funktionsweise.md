# Funktionsweise

## Regelkette

Raumklima entscheidet pro Raum nach dieser Reihenfolge:

1. **Heizpause** – außerhalb der Saison / zu mild
2. **Abwesenheit** – niemand zu Hause, abhängig von Stufe
3. **Boost** – zeitlich begrenzt wärmer
4. **Zeitplan** – explizites Zeitfenster
5. **Ruhezeit** – nachts, z. B. Schlafzimmer
6. **Vorheizen** – vor Zeitfenster / Ankunft
7. **Leerer Raum / Sonne** – Absenkung bzw. Solar-Einfluss
8. **Wunschtemperatur** – Standard

Der jeweils erste zutreffende Punkt gewinnt.

## Fühler und Abgleich

- Gerechnet wird nach dem **Raumfühler**, nicht nach dem Sensor am Heizkörper.
- **Offset** schreibt die Korrektur direkt ins Thermostat.
- **Sollwert-Ausgleich** schreibt einen höheren/tiefen Sollwert, wenn das Gerät keinen Offset kennt.
- **Hysterese** schaltet das Ventil ganz auf/zu, wenn das Gerät keine stufenlose Regelung kann.

## Fensterlogik

- Fenster auf → Pause nach der eingestellten Verzögerung
- Fenster zu → weiter nach der eingestellten Verzögerung
- Kontakte und Dachluken (`cover`) werden unterstützt

## Anwesenheit

- Personen mit Ortung, Zone, Gäste-Schalter
- „Kurz weg“ / „länger weg“
- Vorheizen bei Annäherung
- Kalendertermine wie „Urlaub“ / „Homeoffice“
- Frostnächte: weniger absenken

## Fußbodenheizung

- Eigene, träge Regelcharakteristik
- Vorlauf/Rücklauf, Band, Takt
- Warnung bei zu geringem Durchfluss

## Verschattung

- Rollläden bei Sonne und nachts
- Modi: aus / nur empfehlen / automatisch
- Handbedienung pausiert für die eingestellte Zeit

## Schimmelschutz

- Hält Räume unterhalb einer Grenze
- Prüft Feuchte, Taupunkt und Temperatur
- Kann Absenkung begrenzen

## Geräteprüfung

Jeder Befehl wird geprüft und wiederholt. Weicht der Sollwert zu stark vom erwarteten Wert ab, wird er seit 2.0.1b4 nicht gesendet und als Warnung protokolliert.

## Ausführliche Beschreibung

[docs/de/funktionsweise.md](https://github.com/Goldi5/Raumklima-2/blob/main/docs/de/funktionsweise.md)