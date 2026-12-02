# Stormbean – Der Weg der Bohne

Live: <https://stormbean.fyi> · Repository: [ffahrenb/stormbean](https://github.com/ffahrenb/stormbean)

Interaktive 3D-Visualisierung für Baristas und Röster:innen: Kaffee im Ursprung – Länder, Verarbeitung, Varietäten, Chemie, Klimarisiko und eigene Röstprofile. Deutsch/Englisch, hell/dunkel, Desktop und Smartphone.

Reine statische Website: HTML, ein JavaScript-Bundle, Texturen, Schriften. Kein Server-Code, keine Cookies, keine Anfragen an Dritte (Schriften und Texturen liegen im Projekt). Röstprofile (CSV) werden nur im Browser gelesen.

## Ansichten

| Tab | Inhalt |
|---|---|
| Karte | Globus ↔ flache Karte, Satellit oder thematisch; Ebenen «Produktion» (USDA 2026/27) und «Klimarisiko»; 11 Hauptländer + 15 Spezialitäten-Herkünfte |
| Weg der Bohne | 3D-Diorama der Aufbereitung (gewaschen, natural, honey, wet-hulled, anaerob) in drei Ebenen: Praxis, Parameter, Chemie |
| Varietäten | 23 Varietäten und Arten als prozedurale 3D-Pflanzen im Vergleich, Merkmale (WCR), vereinfachter Stammbaum |
| Chemie | Anatomie der Kirsche, Röst-Ausblick, **Röstprofil-Import (CSV)** |
| Klima | Modellberg mit Temperaturbändern, Erwärmungsregler, Studienlage |
| Quellen | Vollständige, nummerierte Quellenliste (auch statisch im HTML) |

Oben rechts: **Führung** (automatischer Rundgang, 12 Szenen; Pfeiltasten, Leertaste, Esc), Grafikqualität (Stern: Umgebungsverdeckung an/aus), Sprache, Hell/Dunkel.

## Lokal entwickeln

Voraussetzung: Node.js 20 oder neuer.

```bash
npm ci             # Abhängigkeiten exakt nach package-lock.json
npm run dev        # baut nach dist/ und beobachtet Änderungen
npm run preview    # zweites Terminal: http://localhost:8080
npm run build      # Produktions-Build nach dist/
```

`dist/` liegt im ZIP bereits fertig gebaut bei – zum reinen Anschauen genügt `npm run preview` (oder irgendein statischer Webserver). Direkt per Doppelklick (`file://`) funktioniert die Seite nicht, weil Browser dann `world.json` und die Texturen nicht laden.

## Projektstruktur

```
src/
  main.js        App: Zustand, Panels, Tabs, Führung, Render-Schleife
  content.js     Texte DE/EN, Verarbeitungsschritte, Hauptländer, Chemie
  specialty.js   Spezialitäten-Herkünfte (Kenia … Jamaika)
  varieties.js   Varietäten, Merkmale, Stammbaum
  climate.js     Klimamodell, Studienwerte, Länder-Kategorien
  sources.js     Quellenliste (wird beim Build ins HTML geschrieben)
  tour.js        Szenen der Führung
  roast.js       CSV-Parser (Artisan + generisch), Phasen, RoR, DTR
  map.js, diorama.js, varview.js, climview.js, bean.js, plant.js, env.js, charts.js, profchart.js
public/
  index.html     Vorlage mit Platzhalter <!--SOURCES-->
  world.json, tex/, fonts/, favicon.svg
scripts/
  build.mjs      esbuild-Bundle + public/ kopieren + Quellen einsetzen
  serve.mjs      kleiner Vorschau-Server ohne Abhängigkeiten
  prep-world.mjs erzeugt public/world.json aus world-atlas (npm run world)
```

Inhalte ändern: Zahlen und Texte stehen in den Daten-Dateien in `src/`. Jede neue Quelle in `src/sources.js` eintragen und per `id` referenzieren (`src: ['usda']`); die Nummerierung entsteht automatisch.

## Röstprofile (CSV)

Im Tab **Chemie → Röstprofil** bis zu drei Dateien laden, hineinziehen oder Text einfügen.

- **Artisan:** *Datei → Export → CSV*. Erkannt werden Kopfzeile (`Date:`, `Unit:`, `CHARGE:` …), Spalten `Time1`, `Time2`, `ET`, `BT`, `Event`.
- **Eigene Tabelle:** Komma, Semikolon oder Tab; Zeit als `mm:ss`, `hh:mm:ss`, Sekunden oder Minuten; Spalten für Zeit, BT und optional ET (Zuordnung im Panel änderbar). °F wird erkannt oder kann gewählt werden.
- Berechnet: Wendepunkt, Trocknungsende (Ereignis oder BT ≥ 150 °C, einstellbar), First Crack (nur aus Ereignis, nie geschätzt), Phasenanteile, DTR, ΔBT und mittlere RoR in der Entwicklung, RoR-Kurve (Steigung über 30 s).

## Veröffentlichen auf stormbean.fyi

Ziel: `https://stormbean.fyi`, gehostet über GitHub Pages; `www.stormbean.fyi` leitet auf die Hauptadresse weiter. Canonical-URL, Vorschaubild (`og-image.jpg`), `robots.txt` und `sitemap.xml` sind bereits auf diese Domain eingestellt.

**Reihenfolge einhalten:** zuerst die Domain bei GitHub eintragen, dann DNS ändern – sonst kann jemand anderes die Domain mit einer eigenen Pages-Seite belegen.


