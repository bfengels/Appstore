# AppStore – Landing Page

Webseite zur Vorstellung der Apps von BF Engels, gehostet als GitHub Pages.

**Live-URL:** https://bfengels.github.io/Appstore/

## App Store Connect URLs

| Feld | URL |
|------|-----|
| Marketing-URL | https://bfengels.github.io/Appstore/ |
| Support-URL | https://bfengels.github.io/Appstore/support.html |
| Datenschutz (IOL calc) | https://bfengels.github.io/Appstore/apps/iol-calc/privacy.html |
| Datenschutz (IOL Konstanten) | https://bfengels.github.io/Appstore/apps/iol-konstanten/privacy.html |
| Datenschutz (TCapture) | https://bfengels.github.io/Appstore/apps/tcapture/privacy.html |

## GitHub Pages aktivieren

1. Repository: `bfengels/Appstore`
2. Diesen Ordner pushen
3. **Settings → Pages → Build and deployment → Branch:** `main`, Ordner `/ (root)`
4. Nach wenigen Minuten ist die Seite unter der Live-URL erreichbar

## Lokale Vorschau

```bash
python3 -m http.server 8080
```

Dann im Browser: http://localhost:8080

## Neue App hinzufügen

1. Ordner unter `apps/<app-name>/` anlegen
2. `index.html` und `privacy.html` erstellen
3. App-Karte in `index.html` ergänzen
4. Support-Abschnitt in `support.html` erweitern

## Hinweis

Bitte die Platzhalter-E-Mail-Adresse in `support.html` und den Datenschutzseiten durch Ihre echte Support-Adresse ersetzen, bevor Sie die App im App Store veröffentlichen.
