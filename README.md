# nordbriselabs – Homepage

Quellcode der Homepage von nordbriselabs. Reines HTML und CSS, kein Build-Schritt, kein
JavaScript, kein Tracking. Ausgeliefert über GitHub Pages.

| Datei | Inhalt |
|---|---|
| `index.html` | Startseite |
| `impressum.html`, `datenschutz.html` | Rechtliches |
| `404.html` | Fehlerseite |
| `assets/style.css` | Gestaltung (Farben und Schriften aus `nordbriselabs/corporate-identity`) |
| `assets/logo/` | Bildmarke und App-Icon aus der Corporate Identity |
| `assets/og-image.png` | Vorschaubild beim Teilen von Links (1200 × 630) |
| `assets/apple-touch-icon.png` | Icon für den Homescreen auf iPhone und iPad |
| `robots.txt`, `sitemap.xml` | Hinweise für Suchmaschinen |
| `assets/fonts/` | Space Grotesk und JetBrains Mono, selbst gehostet |

## Lokal ansehen

```bash
python3 -m http.server 8000
```

Dann <http://localhost:8000> öffnen.

## Veröffentlichen

Settings › Pages › Source: „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.

Nach jeder Änderung an `assets/style.css` die Versionsnummer `?v=…` im
Stylesheet-Link aller vier HTML-Seiten um eins erhöhen. Sonst zeigen Browser mit
zwischengespeicherter Datei die neue Seite mit der alten Gestaltung.

## Lizenzen

- Texte und Code dieser Seite: © nordbriselabs. Name und Logo sind nicht frei verwendbar
  (siehe Corporate Identity).
- Space Grotesk und JetBrains Mono stehen unter der
  [SIL Open Font License 1.1](https://openfontlicense.org).
