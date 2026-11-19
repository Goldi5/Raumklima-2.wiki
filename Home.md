# Raumklima – Wiki

**Raumklima** macht aus einem Heizkörperthermostat ein intelligentes Raumthermostat: geregelt wird nach einem echten Raumfühler, bei offenem Fenster pausiert, beim Lüften beraten, bei Abwesenheit abgesenkt – und im Sommer gar nicht erst geheizt.

> Aktuelle Version: **2.0.1b5**  
> Ausführliche Dokumentation: [docs/de](https://github.com/Goldi5/Raumklima-2/tree/main/docs/de) · [PDF-Handbuch](https://github.com/Goldi5/Raumklima-2/releases/latest/download/Raumklima-Handbuch.pdf)

## Einstieg

- [[Installation]] – Marketplace, erster Raum, Dashboard
- [[Bedienung]] – Karte, Boost, Handbetrieb, Zeitplan
- [[Einstellungen]] – Allgemein, Räume, System & Diagnose
- [[Funktionsweise]] – Regelkette, Sensoren, Anwesenheit, Fenster, Fußboden, Verschattung

## Hilfe

- [[Fehlerbehebung]] – typische Probleme und Lösungen
- [[Diagnose]] – Diagnose-Datei, Debug-Protokoll, Ziel-History
- [[Geraete-und-Thermostate]] – unterstützte Geräte und Eigenheiten
- [[FAQ]] – häufige Fragen
- [[Referenz]] – Entitäten und Automationen

## Grundidee

Raumklima schreibt nicht einfach einen Sollwert, sondern prüft ihn: Kommt der Wert am Thermostat an? Hält das Gerät ihn? Weicht er zu stark ab? Seit 2.0.1b4 verhindert ein **Sollwert-Guard**, dass Raumklima einen unplausibel hohen Wert immer wieder schickt. Die **Ziel-History** in der Diagnose zeigt, welcher Sollwert mit welchem Plan-Ziel geschrieben wurde.

## Links

- [Repo](https://github.com/Goldi5/Raumklima-2)
- [Issues](https://github.com/Goldi5/Raumklima-2/issues)
- [Releases](https://github.com/Goldi5/Raumklima-2/releases)
- [Roadmap](https://github.com/Goldi5/Raumklima-2/blob/main/ROADMAP.md)