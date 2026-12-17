# Home-Assistant-Blueprints

Eigene Blueprints für diese Installation. Das Repository ist öffentlich, damit Home Assistant sie über die `source_url` importieren kann.

| Ordner | Inhalt |
| --- | --- |
| `automations/` | Blueprint-YAML |
| `docs/` | Beschreibung je Blueprint |
| `images/` | Grafiken für Blueprint-Beschreibungen |

| Blueprint | Doku |
| --- | --- |
| Universelles Akku-Lademanagement V1 | [docs/charge_manager_v1.md](docs/charge_manager_v1.md) |
| Universeller Taster-Dimmer (Press/Release) | [docs/universal_taster_dimmer_steuerung.md](docs/universal_taster_dimmer_steuerung.md) |
| Rollladensteuerung V2 mit Sonderprogramm | [docs/cover_automation_v2.md](docs/cover_automation_v2.md) |

Vorlage für die Rollladensteuerung ist [TheRealSimon42/ha-blueprints](https://github.com/TheRealSimon42/ha-blueprints), nur zum Lesen. Dorthin wird nicht gepusht.

Auf der Home-Assistant-Instanz liegen eigene Blueprints unter `blueprints/automation/bruns8234/`. Aktualisieren heißt in Home Assistant „Blueprint erneut importieren“. Die `source_url` zeigt auf die Datei in diesem Repository.

Eine von [TheRealSimon42/ha-blueprints](https://github.com/TheRealSimon42/ha-blueprints) übernommene Fassung nennt dort Herkunft und Lizenz.
