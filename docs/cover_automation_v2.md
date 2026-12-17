# Rollladensteuerung V2 mit Sonderprogramm

**Blueprint:** `automations/cover_automation_v2.yaml` · Mindestversion: Home Assistant 2026.11

Diese Fassung übernimmt die [Rollladensteuerung V2 von TheRealSimon42](https://github.com/TheRealSimon42/ha-blueprints/blob/main/automations/cover_automation_v2.yaml). Das Vorlagen-Repository enthält keine Lizenzdatei. Urheber der Vorlage bleibt TheRealSimon42. Die vollständige Beschreibung von Morgen, Fenster, Nacht, Sturm, Beschattung und Sonnenheizen steht in der [Dokumentation der Vorlage](https://github.com/TheRealSimon42/ha-blueprints/blob/main/docs/cover_automation_v2.md).

Ergänzt ist nur das Sonderprogramm. Leere Felder lassen das Verhalten der Vorlage unverändert.

## Sonderprogramm

Drei optionale Felder:

| Feld | Leer | Bedeutung |
| --- | --- | --- |
| Sonderprogramm-Schalter | kein Sensor | kein Sonderprogramm |
| Position im Sonderprogramm | 0 | Position in %, solange das Programm gilt |
| Zweite Schließzeit | 00:00:00 | keine zweite Fahrt |

Solange der Schalter an ist, gilt die Sonderposition ab Mittag bis zur zweiten Schließzeit. 0 schließt komplett. Vor Mittag, ab der zweiten Schließzeit und bei ausgeschaltetem Schalter gilt die normale Zielposition für nachts. Die Mittagsgrenze verhindert, dass die Sonderposition am nächsten Morgen wieder gilt: 07:30 liegt rechnerisch vor 22:00.


Die zweite Schließzeit startet dieselbe Nachtfahrt noch einmal, aber nur wenn der Schalter zu dieser Uhrzeit noch an ist. Sie fährt auf die normale Nachtposition, nicht auf die Sonderposition. 00:00:00 ist die Aus-Stellung: der Auslöser um Mitternacht wird verworfen.

Die Uhrzeit muss nach dem Abendstart und vor Mitternacht liegen. Eine zweite Fahrt nach Mitternacht ist nicht vorgesehen.

Ein offenes oder gekipptes Fenster wird bei der zweiten Fahrt genauso behandelt wie beim normalen Abendstart: Lüftungs- oder Kippposition, sofern das im Nachtbereich so eingestellt ist. Ohne Fenstersensor schließt die zweite Fahrt auf die normale Nachtposition.

## Bekannte Grenze

Die wirksame Nachtposition wird beim Start eines Laufs festgelegt. Die zweite Schließzeit ist ein eigener Lauf und nimmt die normale Nachtposition. Wartet ein Lauf auf das Schließen des Fensters, wird die Nachtposition danach neu berechnet, damit ein Fenster, das erst nach der zweiten Schließzeit zugeht, nicht wieder auf die Sonderposition fährt.

Die Sonderposition gilt nicht über Mitternacht hinaus. Eine zweite Schließzeit nach Mitternacht ist nicht vorgesehen. Das morgendliche Bewegungs-Öffnen vergleicht mit der normalen Nachtposition, nicht mit der Sonderposition.
