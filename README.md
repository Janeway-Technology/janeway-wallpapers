<!-- readme-kopf:anfang (erzeugt: dev/readme-kopf.py) -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Janeway-Technology/.github/main/assets/wortmarken/janeway-wallpapers-dunkel.svg">
    <img alt="Janeway Wallpapers" src="https://raw.githubusercontent.com/Janeway-Technology/.github/main/assets/wortmarken/janeway-wallpapers-hell.svg" width="440">
  </picture>
</p>

<p align="center"><b>Live-Hintergründe für Jane on Android und Linux: das Janeway-Signet als Punktraster, als reine Daten ohne App-Update</b></p>

<p align="center"><a href="https://github.com/Janeway-Technology">Janeway Technology</a> › <a href="https://github.com/Janeway-Technology/janeway-suite">Janeway Suite</a> › Wallpapers</p>
<!-- readme-kopf:ende -->

---

## Was es ist

Live-Hintergründe für Jane on Android (später auch Jane on Linux): das Janeway-Signet als lebendiges Punktraster, das der Neigung des Geräts folgt. Dieses Repo enthält **nur Daten**, keinen Code. Jane on lädt den Katalog von hier und zeigt neue Hintergründe ohne neue App-Version.

## Hintergründe

| Kopf | Kopf mit Schriftzug | Kopf, Neigung umgekehrt |
|:---:|:---:|:---:|
| <img src="wallpapers/kopf/preview.webp" width="200" alt="Kopf: das Janeway-Signet als Punktraster, Strähnen wehen nach links"> | <img src="wallpapers/kopf_wort/preview.webp" width="200" alt="Kopf mit Schriftzug: Signet und Janeway als ein Block"> | <img src="wallpapers/kopf_umgekehrt/preview.webp" width="200" alt="Kopf, Neigung umgekehrt: wie Kopf, reagiert andersherum auf die Neigung"> |
| Das Signet mittig, die Strähnen wehen nach links. | Signet und Janeway als ein Block. | Wie Kopf, nur reagiert er andersherum auf die Neigung. Ab Jane on 0.4.25 (Engine 2). |

| Kopf groß | AI Chat | Automations | Messenger |
|:---:|:---:|:---:|:---:|
| <img src="wallpapers/kopf_unten/preview.webp" width="160" alt="Kopf groß: Büste auf der Unterkante"> | <img src="wallpapers/ai_chat/preview.webp" width="160" alt="AI Chat: Funken-Zeichen als Punktraster"> | <img src="wallpapers/automations/preview.webp" width="160" alt="Automations: Blitz als Punktraster"> | <img src="wallpapers/messenger/preview.webp" width="160" alt="Messenger: Sprechblase als Punktraster"> |
| Der Kopf groß, die Büste steht auf der Unterkante. | Das Zeichen von AI Chat, jede linke Kante löst sich im Wind. | Der Blitz von Automations. | Die Sprechblase von Messenger. |

## Nutzen

**Android:** Jane on Android installieren (Labs: [janewaylabs.com/jane-on-android](https://janewaylabs.com/jane-on-android/)), dann Einstellungen › Design › Live-Hintergrund › Festlegen. Der Hintergrund läuft auf Start- und Sperrbildschirm, folgt der Neigung, ein Tippen auf eine freie Stelle schickt eine Welle hindurch. Unsichtbar rechnet er nichts.

**Linux:** folgt mit Jane on Linux.

## Format

`catalog.json` listet alle Hintergründe. Jane on zeigt nur Einträge, deren `engine` es kennt; ältere Versionen blenden neuere Effekte aus, statt abzustürzen.

```json
{ "format": 1, "wallpapers": [
  { "id": "kopf", "name": "Kopf", "description": "…", "path": "wallpapers/kopf", "engine": 1, "version": "1.0.0" } ] }
```

Je Hintergrund ein Ordner unter `wallpapers/<id>/`:

| Datei | Inhalt |
|---|---|
| `mask.png` | Die Form: weiß, Alpha = Form (über 127 zählt), transparenter Grund, 300 bis 400 px breit. Dünne Linien (unter etwa 3 px) werden Strähnen im Wind. |
| `scene.json` | Anordnung und Raster, siehe unten. |
| `preview.jpg` | Standbild hochkant, 360 px breit, für die Auswahl in der App. |
| `preview.webp` | Animierte Vorschau für diese Seite. |

```json
{
  "format": 1,
  "id": "kopf",
  "mask": { "file": "mask.png", "width": 300, "padding": 6 },
  "portrait":  { "height": 0.38, "x": 0.5,  "y": 0.47,  "pivot": 0 },
  "landscape": { "height": 0.5,  "x": 0.82, "y": 0.753, "pivot": 0.5 },
  "grid": 3.4,
  "textFrom": 0
}
```

| Feld | Bedeutung | Erlaubt |
|---|---|---|
| `mask.width`, `mask.padding` | Breite, auf die die Maske skaliert wird, und Luft drumherum (Pixel) | 100 bis 600, 0 bis 32 |
| `portrait`, `landscape` | Höhe der Form als Anteil der Bildschirmhöhe, Mitte `x`/`y` als Anteil, Drehpunkt in Formhöhen ab der Mitte (0,5 = Unterkante) | Höhe 0,1 bis 1, x/y 0 bis 1, pivot -0,5 bis 0,5 |
| `grid` | Rasterabstand in Punkten einer 390 breiten Hochkant-Ansicht | 2 bis 6 |
| `textFrom` | Ab dieser Höhe der Maske (Anteil) ist es Schrift: jede linke Buchstabenkante löst sich im Wind | 0 (keine Schrift) bis 1 |
| `tilt` | Neigung: Vorzeichen = Richtung, Betrag = Stärke; fehlt es, gilt 1. Braucht `engine` 2 im Katalog | -1,5 bis 1,5 |

Werte außerhalb der Bereiche verwirft die App samt Eintrag.

| `engine` | Kann | Ab Jane on Android |
|---|---|---|
| 1 | Maske, Anordnung, Raster, Schrift | 0.4.24 |
| 2 | dazu `tilt` | 0.4.25 |

## Neuen Hintergrund hinzufügen

1. Maske zeichnen oder aus einem Logo ableiten (weiß auf transparent), als `wallpapers/<id>/mask.png` ablegen.
2. `scene.json` und `preview.jpg` dazu, Eintrag in `catalog.json`.
3. `VERSION` und `CHANGELOG.md` anheben, committen, pushen. Jane on sieht ihn beim nächsten Öffnen der Auswahl.

## Weiterführend

[janeway-device](https://github.com/Janeway-Technology/janeway-device) (Jane on Android und Linux, die Engine) · Spec `docs/superpowers/specs/2026-11-27-jane-on-live-hintergrund-design.md` in janeway-suite · [CHANGELOG.md](CHANGELOG.md)

© Janeway Technology, alle Rechte vorbehalten. Signet und Wortmarke sind Marken von Janeway Technology.

---

<p align="center"><sub>Janeway Technology · Neuruppin, Brandenburg</sub></p>
