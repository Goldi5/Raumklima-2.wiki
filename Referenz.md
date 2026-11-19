# Referenz

## Entitäten pro Raum

| Entität | Bedeutung |
|---|---|
| `climate.<raum>` | Virtuelles Raumthermostat |
| `sensor.<raum>_status` | Status: heating, idle, off, window_open … |
| `sensor.<raum>_synchronisierung` | sync: ok, pending, failed |
| `binary_sensor.<raum>_problem` | Gesundheit: Warnungen/Fehler |
| `binary_sensor.<raum>_fenster` | Fenster offen/zu |
| `switch.<raum>_fensterlogik` | Fensterlogik an/aus |
| `switch.<raum>_lueftungs_benachrichtigungen` | Lüft-Hinweise |
| `button.<raum>_warmer_boost` | Boost |
| `number.<raum>_mindesttemperatur_beim_lueften` | Mindesttemperatur |
| `number.<raum>_max_abkuehlung_beim_lueften` | Max. Abkühlung |
| `select.<raumklima>_season_mode` | Betriebsart: auto/always/pause |

## Ereignisse

Raumklima nutzt Home-Assistant-Ereignisse für eigene Automationen, u. a.:

- `raumklima_window_opened`
- `raumklima_window_closed`
- `raumklima_airing_please_close`
- `raumklima_airing_please_open`
- `raumklima_trv_failure`
- `raumklima_season_changed`

Die genauen Namen und Attribute stehen in [docs/de/referenz.md](https://github.com/Goldi5/Raumklima-2/blob/main/docs/de/referenz.md).

## Automations-Beispiele

```yaml
trigger:
  - platform: event
    event_type: raumklima_window_opened
action:
  - service: notify.mobile_app
    data:
      message: "Fenster offen – Heizung pausiert"
```

## Siehe auch

- [[Einstellungen]]
- [[Funktionsweise]]
- [[Diagnose]]