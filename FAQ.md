# Häufige Fragen

## Was ist Raumklima?

Ein virtuelles Raumthermostat für Home Assistant. Es regelt Heizkörperthermostate nach einem echten Raumfühler und übernimmt Fensterlogik, Abwesenheit, Lüften, Schimmelschutz, Heizsaison und optional Verschattung, Fußbodenheizung und Energie.

## Welche Thermostate funktionieren?

Jedes `climate`-Thermostat mit einstellbarer Temperatur. Details: [[Geraete-und-Thermostate]].

## Warum heizt der Raum, obwohl das Ziel erreicht ist?

Status prüfen: Boost, Handbetrieb, Zeitplan, Fenster, „Thermostat reagiert nicht“. Wenn das Ventil 0 % meldet, zählt der Raum seit 1.3.0b7 nicht als heizend. Wenn das Gerät trotzdem warm wird, ist es ein Geräte-/Ventilproblem.

## Warum steht am Thermostat 26 °C, wenn 22 °C gewünscht sind?

Das Gerät hält einen eigenen hohen Wert. Raumklima schreibt den Sollwert; das Gerät springt zurück. Seit 2.0.1b4 wird ein unplausibel hoher Sollwert nicht mehr gesendet. Bitte Zeitprogramm/Comfort/Boost am Gerät prüfen und eine Diagnose anhängen.

## Kann Raumklima Warmwasser steuern?

Nein. Raumklima steuert nur den Heizkreis. Warmwasser läuft über die Zeitprogramme der Therme/ViCare.

## Wie schalte ich das Debug-Log aus?

**System & Diagnose → Debug-Protokoll** aus. Seit 2.0.1b5. Die Diagnose behält Entscheidungs-Log, Verlauf und Ziel-History; nur reine DEBUG-Zeilen fehlen.

## Wie bekomme ich die Diagnose?

Einstellungen → Geräte & Dienste → Raumklima → Raum/Allgemein → ⋮ → Diagnose herunterladen. Details: [[Diagnose]].

## Wo finde ich die ausführliche Doku?

[docs/de](https://github.com/Goldi5/Raumklima-2/tree/main/docs/de) und das [PDF-Handbuch](https://github.com/Goldi5/Raumklima-2/releases/latest/download/Raumklima-Handbuch.pdf).