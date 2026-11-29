# Deutschland-Kompendium

Ein Nachschlagewerk zur Bundesrepublik Deutschland als Web-App: Bundesländer, Landkreise, Städte, Geografie, Grundgesetz, Staat und Politik, Geschichte mit großem Zeitstrahl, Weltkriegskarten, Innovation, Lernmodus, Quiz und Spiele.

Die App besteht aus einer einzigen Datei (`index.html`) und läuft komplett im Browser. Dazu kommen ein Manifest und ein Service Worker, damit sie sich auf dem iPhone oder Android-Gerät wie eine echte App auf den Home-Bildschirm legen lässt und auch offline funktioniert.

## Veröffentlichen mit GitHub Pages

1. Auf GitHub ein neues Repository anlegen (z. B. `deutschland-kompendium`). Es muss **öffentlich** sein, wenn du GitHub Pages mit einem kostenlosen Konto nutzt.
2. Alle Dateien dieses Ordners hochladen – entweder über **Add file → Upload files** (alle Dateien hineinziehen; `.nojekyll` ist versteckt – ggf. im Finder mit Cmd+Shift+. einblenden) oder per Git:
   ```bash
   git init
   git add .
   git commit -m "Deutschland-Kompendium"
   git branch -M main
   git remote add origin https://github.com/DEIN-NAME/deutschland-kompendium.git
   git push -u origin main
   ```
3. Im Repository **Settings → Pages** öffnen, unter *Build and deployment* als Quelle **Deploy from a branch** wählen, Branch **main** und Ordner **/ (root)**, dann **Save**.
4. Nach ein bis zwei Minuten ist die App erreichbar unter
   `https://DEIN-NAME.github.io/deutschland-kompendium/`

## Auf den iPhone-Home-Bildschirm legen

1. Die Adresse in **Safari** öffnen (nicht in einer anderen App).
2. Unten auf **Teilen** tippen (Quadrat mit Pfeil nach oben).
3. **Zum Home-Bildschirm** wählen, Namen bestätigen, **Hinzufügen**.

Die App startet danach im Vollbild ohne Browserleiste, mit eigenem Symbol. Nach dem ersten Öffnen funktioniert sie auch ohne Internet (die Schriftarten werden beim ersten Online-Start zwischengespeichert).

Auf Android: in Chrome die Seite öffnen, Menü (⋮) → **App installieren** bzw. **Zum Startbildschirm hinzufügen**.

## Aktualisieren

1. Neue `index.html` ins Repository hochladen (die alte ersetzen).
2. In `sw.js` die Zeile `const VERSION = 'kompendium-v1';` hochzählen (z. B. `v2`), damit installierte Apps die neue Fassung sicher übernehmen.
3. Die App auf dem iPhone einmal mit Internet öffnen; spätestens beim zweiten Start ist die neue Version da.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | die komplette App (rund 10 MB, alle Daten eingebettet) |
| `manifest.webmanifest` | Name, Farben und Symbole für die Installation |
| `sw.js` | Service Worker für Offline-Nutzung |
| `apple-touch-icon.png` | App-Symbol für das iPhone |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | App-Symbole für Android |
| `favicon-32.png` | Browser-Tab-Symbol |
| `.nojekyll` | verhindert, dass GitHub Pages die Dateien umwandelt |

## Datenquellen und Lizenzen

Die Inhalte nennen ihre Quellen jeweils in der App. Einige eingebettete Kartendaten stehen unter eigenen Lizenzen, unter anderem:

- historische Grenzen: *historical-basemaps* (A. Ourednik, GPL-3.0)
- Küsten und Ländergrenzen: Natural Earth (gemeinfrei)
- Seeumrisse: © OpenStreetMap-Mitwirkende (ODbL), über *geo-maps*
- Höhenmodell: GEBCO
- Österreichische Gemeinden: Statistik Austria (CC BY 4.0)

Bitte diese Lizenzen beachten, wenn du das Repository öffentlich machst.
