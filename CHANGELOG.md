# DevWerk – Changelog

## v1.1.0 · Build 2 · 10.12.2026
- DevWerk als eigene App: Android-APK (Capacitor) und Windows-App mit Installer (Electron)
- Automatischer Build über GitHub Actions bei jedem Push, Ergebnis als GitHub-Release
- Keine öffentliche Webseite mehr nötig, das App-Repo bleibt privat
- Android-APK mit festem Signaturschlüssel (aus Repo-Secrets), damit Updates über die alte Version installierbar sind
- Backup-Export auf Android über „Teilen/Speichern“
- Externe Links öffnen im Standard-Browser
- DevWerk im Startbestand mit dem eigenen Repo `DavidDigital-de/devwerk` verknüpft

## v1.0.0 · Build 1 · 10.12.2026
- Erste Version von DevWerk (Nachfolger-Konzept von WissensWerk Team, ohne eigenen Server)
- Dashboard mit Kennzahlen, Portfolio nach Status, anstehenden Releases, dringenden Bugs, letzten Commits, neuem Feedback und neuen Ideen
- Projektakte je App: Übersicht mit Entwicklungsstand und Roadmap, Ideen, Aufgaben, Bugs, Releases, Feedback, GitHub, Dokumentation, Verlauf
- Ideenpool global und je App mit Kategorien, Priorität, Sternebewertung, Kommentaren und Umwandlung in Aufgaben
- Aufgaben als Kanban, Bugs mit Schweregrad, Releaseplan, Versionshistorie und Changelog-Generator
- Feedback mit Umwandlung in Bug, Aufgabe oder Idee
- Synchronisation zwischen Geräten über ein privates GitHub-Repo
- GitHub-Abgleich: Commits, Version aus dem Code, Releases, Tags, Pull Requests, optional Issues
- Startbestand mit 19 Projekten, Backup-Export/-Import, Suche, Hell/Dunkel
