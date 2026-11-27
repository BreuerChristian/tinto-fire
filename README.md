# Tinto (Fire-App)

Mehrsprachiges Farbpuzzle als Android-App für Amazon Fire Tablets und Fire TV.
Web-App in `www/index.html` (eine Datei, offline, Daten nur in localStorage), verpackt mit Capacitor.

- App-ID: `de.breuer.tinto`
- Build: GitHub Actions (`.github/workflows/build-apk.yml`), signierter APK im Release `latest`
- Fire TV: Manifest-Features `leanback` und `touchscreen (optional)` werden im Workflow gesetzt; Bedienung per D-Pad
- Signierschlüssel liegt unter `~/amazon-keys/tinto-fire/` (nicht im Repo)
