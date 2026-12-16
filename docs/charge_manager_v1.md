# Universelles Akku-Lademanagement V1

**Blueprint:** `automations/charge_manager_v1.yaml` · Mindestversion: Home Assistant 2026.10

Eine Instanz pro Akku. Der Ladestand, das Ladegerät und zwei Merker-Helfer sind Pflicht. Gemeinsame Uhrzeiten können fest im Blueprint stehen oder über je einen `input_datetime`-Helfer nur mit Uhrzeit kommen.

## Was die laufende Fassung tut

Der Zyklus merkt sich in `cycle_helper`, dass nachgeladen werden soll. Das Ladegerät wird nur innerhalb des Zeitfensters eingeschaltet.

| Auslöser | Wirkung |
| --- | --- |
| Ladestand unter 20 % | `cycle_helper` wird an. Liegt die Uhrzeit im Fenster, geht das Ladegerät an. |
| Jede Minute, Zyklus an, Uhrzeit im Fenster, Ladegerät aus | Ladegerät geht an. So startet ein unterbrochener Zyklus wieder, wenn das Fenster beginnt. |
| Ladestand über 79 % | Ladegerät aus, `cycle_helper` aus. Der Zyklus ist zu Ende. |

Das Fenster gilt nur am selben Tag: Startzeit kleiner oder gleich jetzt und jetzt kleiner als Endzeit. Ein Fenster über Mitternacht (zum Beispiel 22:00 bis 06:00) wird nie als offen erkannt.

Die Uhrzeit kommt vom Dashboard-Helfer, wenn dessen Entität nicht leer ist, sonst von der festen Uhrzeit. Ein `input_datetime` nur mit Uhrzeit liefert einen Zustand wie `08:00:00`.

## Was die Beschreibung verspricht und der Ablauf nicht tut

- `is_start_minute` und `is_end_minute` werden in Bedingungen benutzt, sind aber nirgends gesetzt. Die Bedingung am Fensterende ist dadurch nicht erfüllt. Das Ladegerät bleibt nach dem Fensterbeginn an, bis der Ladestand über 79 % liegt. Ein Abschalten zur Endzeit findet nicht statt.
- Der Minuten-Auslöser hat `enabled: !input cycle_helper`. Der Input ist eine Entitäts-ID, nicht der Ein/Aus-Zustand des Helfers. Der Auslöser ist damit nicht an den laufenden Zyklus gebunden.
- `faulty_helper` ist ein Pflichtfeld und wird im Ablauf nicht gelesen und nicht gesetzt.
- Der optionale Ladestatus-Sensor wird nur in eine Variable gelegt. `trickle_charge`, `charge` und abweichende Zustände werden nicht geprüft. Es gibt keinen Abbruch und keinen Fehlerstatus.
- Überhitzung, Temperaturgrenze und Benachrichtigungen stehen in der Blueprint-Beschreibung und kommen im Ablauf nicht vor.
- Aktionen nutzen noch `service:` statt `action:`. Home Assistant 2026 akzeptiert das.

Diese Punkte sind der Stand der Datei auf der Instanz. Sie sind hier dokumentiert und nicht stillschweigend umgebaut, damit bestehende Automationen beim bloßen Ablegen derselben Datei dasselbe tun.

## Einrichtung

1. Zwei `input_boolean`-Helfer anlegen: einer für den laufenden Zyklus, einer ist als Fehlerstatus vorgesehen und wird von dieser Fassung nicht geschaltet.
2. Optional zwei `input_datetime`-Helfer nur mit Uhrzeit, ohne Datum. Ein Helfer mit Datum und Uhrzeit feuert nicht als tägliche Grenze.
3. Optional einen Sensor mit Geräteklasse `enum` für den Ladestatus.
4. Blueprint-Instanz anlegen und Ladestand, Ladegerät und beide Merker wählen.

`source_url` zeigt auf dieses private Repository. Home Assistant kann die Datei ohne Anmeldung nicht von GitHub nachladen. Aktualisieren heißt die Datei nach `blueprints/automation/bruns8234/` legen und die Blueprints neu laden.
