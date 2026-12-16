# Universelles Akku-Lademanagement V1

**Blueprint:** `automations/charge_manager_v1.yaml` · Mindestversion: Home Assistant 2026.10

Eine Instanz pro Akku. Pflicht sind Ladestand, Ladegerät, Zyklus-Helfer und Fehler-Helfer. Uhrzeiten, Ladestatus, Temperatur und Warnmeldung sind optional.

## Zyklus

Unter 20 % wird der Zyklus-Helfer eingeschaltet, sofern der Fehler-Helfer aus ist und weder Ladestatus noch Temperatur einen Abbruch verlangen. Liegt die Uhrzeit im Fenster, geht das Ladegerät sofort an. Sonst bleibt es aus, der Zyklus-Helfer aber an.

Über 79 % gehen Ladegerät und Zyklus-Helfer aus. Der Fehler-Helfer bleibt unberührt.

Jede Minute gilt, solange der Zyklus an ist:

| Lage | Ladegerät |
| --- | --- |
| Im Fenster und aus | ein |
| Außerhalb des Fensters | aus |

Der Zyklus-Helfer überbrückt die Pause bis zum nächsten Fenster.

Das Fenster am selben Tag gilt von der Startzeit einschließlich bis vor der Endzeit. Liegt die Startzeit nach der Endzeit, läuft es über Mitternacht: ab Startzeit bis Mitternacht und von Mitternacht bis vor der Endzeit. Gleiche Start- und Endzeit ist kein Fenster, es wird nicht geladen.

Die Uhrzeit kommt vom `input_datetime`-Helfer nur mit Uhrzeit, wenn einer gewählt ist, sonst von der festen Zeit. Beide Formen liefern `08:00:00`.

## Ladestatus

Ohne Sensor entfällt die Prüfung. Während eines Zyklus sind `trickle_charge` und `charge` erlaubt. `unavailable` und `unknown` sind kein Fehler. Jeder andere bekannte Zustand, auch `discharge` oder `state_unknown`, bricht ab.

## Überhitzung

Ohne Temperatursensor entfällt die Prüfung. Erreicht der Messwert während eines Zyklus die Höchsttemperatur (Vorgabe 45 °C), bricht der Zyklus ab. Ein Wert, der schon darüber liegt, wird spätestens beim nächsten Minutenlauf erkannt.

## Abbruch und Quittieren

Ladegerät aus, Zyklus-Helfer aus, Fehler-Helfer an. Danach läuft die optionale Warnaktion. Leer heißt keine Meldung.

Solange der Fehler-Helfer an ist, startet kein neuer Zyklus und das Ladegerät geht nicht wieder an. Quittieren heißt, den Helfer von Hand auszuschalten.

## Einrichtung

1. Zwei `input_boolean` anlegen: Zyklus und Fehler.
2. Optional je einen `input_datetime` nur mit Uhrzeit für Start und Ende.
3. Optional den Ladestatus-Sensor und den Temperatursensor wählen.
4. Optional unter Warnmeldung eine Benachrichtigung eintragen.

`source_url` zeigt auf dieses private Repository. Home Assistant lädt die Datei ohne Anmeldung nicht von GitHub. Aktualisieren heißt die Datei nach `blueprints/automation/bruns8234/` legen und die Blueprints neu laden.
