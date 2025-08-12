# Streak Button (PWA)

Ein superleichter Ein-Knopf-Streak-Tracker als Progressive Web App.

**Features**
- Offlinefähig (Service Worker)
- Lokale Speicherung (localStorage)
- Ein Klick pro Tag; verhindert Doppel-Klick am selben Tag
- Zeigt aktuelle Serie und beste Serie
- „Rückgängig“ und „Zurücksetzen“

**iOS Installation**
1. Seite in Safari öffnen (HTTPS).
2. Teilen → *Zum Home-Bildschirm*.
3. App vom Home-Screen starten.

**Deploy auf GitHub Pages**
1. Neues Repo erstellen (z. B. `streak-button`), Dateien pushen.
2. `Settings → Pages → Source: GitHub Actions` wählen.
3. Der Workflow `.github/workflows/deploy.yml` veröffentlicht automatisch.

Die Seite ist dann unter `https://<dein-username>.github.io/<repo>/` erreichbar.
