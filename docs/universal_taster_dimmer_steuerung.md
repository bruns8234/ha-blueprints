# Universeller Taster-Dimmer (Press/Release)

**Blueprint:** `automations/universal_taster_dimmer_steuerung.yaml` · Mindestversion: Home Assistant 2024.10

Eine Instanz pro Taster und Licht. Der Taster muss als `sensor` die Zustände `press` und `release` liefern. Das Licht wird als einzelne Entität gewählt, nicht als Bereich, weil Helligkeit und Ein/Aus an genau dieser Entität gelesen werden.

## Ablauf

1. `press` startet die Automation und wartet bis zum Schwellwert auf `release`. Standard sind 400 ms.
2. Kommt `release` rechtzeitig, schaltet `light.toggle` das Licht um.
3. Kommt es nicht, wird gedimmt, solange der Sensor auf `press` bleibt.
   - Ist das Licht aus, wird der Richtungshelfer auf an gesetzt. Der erste Lauf dimmt also hoch.
   - Jeder Schritt setzt `brightness_pct` aus der aktuellen Helligkeit plus oder minus die Schrittweite, begrenzt durch Minimum und Maximum. Helligkeit 0 bis 255 wird dafür durch 2,55 auf Prozent gerechnet.
   - Zwischen den Schritten liegt die Schrittverzögerung.
4. Nach dem Loslassen wechselt der Richtungshelfer. Der nächste lange Druck dimmt in die andere Richtung.

`mode: restart` bricht einen laufenden Dimmvorgang ab, wenn derselbe Taster erneut `press` meldet.

## Grenzen

- Der Sensor muss die Wörter `press` und `release` als Zustand liefern. Ein `event`-Entitätstyp oder andere Texte (`on`, `toggle`, `brightness_move_up`) starten diesen Ablauf nicht.
- Kurzer Druck schaltet immer um, auch mitten in einem gedimmten Zustand. Er setzt die Dimmrichtung nicht zurück.
- Beim Erreichen von Minimum oder Maximum läuft der Schritt weiter auf dem Anschlag, bis losgelassen wird. Die Richtung dreht erst danach um.
- Gruppe als Licht funktioniert nur, wenn die Gruppenentität selbst `brightness` meldet. Sonst rechnet der Schritt von 0 aus.

## Einrichtung

1. `input_boolean` für die Dimmrichtung anlegen. An bedeutet hoch, aus bedeutet runter.
2. Instanz anlegen, Taster-Sensor und Licht wählen, den Helfer zuordnen.
3. Schwellwert, Grenzen, Schrittweite und Tempo nur anpassen, wenn die Vorgaben nicht passen.

`source_url` zeigt auf dieses private Repository. Home Assistant kann die Datei ohne Anmeldung nicht von GitHub nachladen. Aktualisieren heißt die Datei nach `blueprints/automation/bruns8234/` legen und die Blueprints neu laden.
