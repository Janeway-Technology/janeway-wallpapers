# janeway-wallpapers

Öffentliches Daten-Repo: Live-Hintergründe für Jane on (Android, später Linux). Kein Code. Jane on lädt
`catalog.json` und `wallpapers/<id>/` von `raw.githubusercontent.com/Janeway-Technology/janeway-wallpapers/main/`.
Format und erlaubte Wertebereiche: README „Format“. Engine und Prüfung der Werte: `janeway-device`
(`platform/android/.../hintergrund/`), Spec `docs/superpowers/specs/2026-11-27-jane-on-live-hintergrund-design.md`.

- **Öffentlich:** nur Grafiken und Zahlen, nie Geheimnisse, keine Kundendaten.
- **`engine` nur anheben, wenn eine Szene einen Effekt braucht, den ältere APKs nicht kennen** (sie blenden sie dann aus).
  Ein neues Feld, das ältere APKs ignorieren dürfen, braucht keine neue Engine.
- **`format` ändert sich nur mit Bruch** (Felder umbenannt/weg); dann zuerst die App, dann hier.
- `id` = Ordnername, klein, `[a-z0-9_]`; nie umbenennen (die App merkt sich die gewählte `id`).
- README ohne Gedankenstriche; Kopf erzeugt `python3 -I dev/readme-kopf.py schreibe` in janeway-suite.
- VERSION + CHANGELOG bei jeder Änderung (Patch).
