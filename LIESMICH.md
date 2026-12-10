# DevWerk – Entwicklungszentrale

**Version 1.1.0 · Build 2 · 10.12.2026** · ein Tool von david.digital

DevWerk dokumentiert alle Apps und Spiele an einem Ort: Projektakten, Ideenpool (global und je App), Aufgaben, Bugs, Releaseplan, Versionshistorie und Feedback.

DevWerk läuft als **eigene App auf Android und Windows**. Eine öffentliche Webseite gibt es nicht. Die Daten werden über ein **privates GitHub-Repo** zwischen Handy und PC synchronisiert. Außerdem liest DevWerk deine Projekt-Repos aus: Commits, Versionen, Releases und auf Wunsch Issues.

---

## Aufbau des Repos

| Datei / Ordner | Zweck |
|---|---|
| `index.html` | Die komplette App |
| `fonts/` | Schrift Inter (OFL-Lizenz) |
| `package.json` | Version (`version`) und Build-Nummer (`build`), Android-Abhängigkeiten |
| `capacitor.config.json` | Einstellungen der Android-App (`de.daviddigital.devwerk`) |
| `assets/` | App-Symbol und Startbild für Android |
| `desktop/` | Windows-App (Electron) |
| `.github/workflows/build.yml` | Baut bei jedem Push APK und Windows-Installer und veröffentlicht sie als Release |

Nichts davon musst du lokal installieren. Gebaut wird nur auf GitHub.

---

## Einrichtung (einmalig)

### 1. Repo privat stellen, Pages aus
`DavidDigital-de/devwerk` → **Settings → General → Danger Zone → Change visibility → Private**.
Falls GitHub Pages aktiv war: **Settings → Pages → Unpublish site**.

### 2. Dateien hochladen
Den Inhalt dieses ZIPs ins Repo hochladen (**Add file → Upload files**), inklusive der Ordner `.github`, `assets`, `desktop` und `fonts`. Vorhandene Dateien werden dabei ersetzt.

> Wenn der Ordner `.github` beim Ziehen nicht mitkommt: **Add file → Create new file**, als Namen `.github/workflows/build.yml` eintippen, den Inhalt der Datei hineinkopieren und auf **Commit changes** klicken.

### 3. Signaturschlüssel als Secrets eintragen
Siehe `DevWerk_Signaturschluessel_LIESMICH.txt` im separaten Schlüssel-ZIP:
**Settings → Secrets and variables → Actions → New repository secret**
- `DEVWERK_KEYSTORE_PASSWORD`
- `DEVWERK_KEYSTORE`

Ohne diese Secrets baut GitHub trotzdem eine APK, aber mit einem Behelfsschlüssel. Spätere Updates lassen sich dann nicht über diese Version installieren.

### 4. Bauen lassen
Jeder Commit auf `main` startet den Build. Manuell geht es unter **Actions → DevWerk bauen → Run workflow**. Nach etwa 8–10 Minuten liegt unter **Releases** ein Release `v1.1.0` mit:
- `DevWerk-1.1.0.apk` für Android
- `DevWerk-Setup-1.1.0.exe` für Windows

### 5. Installieren
- **Android:** Das Release im Handy-Browser öffnen (bei GitHub angemeldet, weil das Repo privat ist), die APK laden und öffnen. Einmalig „Installation aus dieser Quelle zulassen“ erlauben.
- **Windows:** Setup ausführen. Weil der Installer nicht kostenpflichtig signiert ist, zeigt Windows SmartScreen einen Hinweis: **Weitere Informationen → Trotzdem ausführen**.

### 6. DevWerk verbinden (auf beiden Geräten)
1. Privates Daten-Repo anlegen, z. B. `DavidDigital-de/devwerk-daten` (Private, mit README).
2. In DevWerk unter **Integrationen** für jedes GitHub-Konto (DavidDigital-de, Benlukan) einen Token eintragen. Rechte: *Contents: Read and write*, *Issues: Read*, *Pull requests: Read*.
3. Das Daten-Repo eintragen und einen Gerätenamen vergeben → **Speichern & verbinden**.
4. Auf dem ersten Gerät: **Daten & Einstellungen → Startbestand laden**.
5. **Repos laden** und jedem Projekt sein Repo zuordnen.

---

## Updates

Version und Build in `package.json` **und** in `index.html` (`const APP=…`) hochzählen, dazu einen Eintrag in `CHANGELOG.md`. Nach dem Push baut GitHub das neue Release. Die APK bzw. das Setup einfach über die alte Version installieren, die Daten bleiben erhalten.

DevWerk verfolgt sich selbst: Im Startbestand ist DevWerk mit `DavidDigital-de/devwerk` verknüpft. Version und Releases erscheinen also automatisch in der Projektakte.

## Synchronisation

- Änderungen werden lokal gespeichert und nach 2–3 Sekunden ins Daten-Repo geschrieben. Beim Öffnen und jede Minute holt DevWerk die Änderungen der anderen Geräte.
- Gleichzeitige Änderungen werden pro Eintrag zusammengeführt, der neuere Eintrag gewinnt. Offline geht nichts verloren.
- Projekt-Repos werden alle 30 Minuten abgefragt (einstellbar):
  - Commits
  - Version aus `pubspec.yaml`, `package.json` oder Unity
  - Releases
  - optional Issues (Label `bug` → Bug, sonst → Aufgabe)

## Sicherheit

- Das App-Repo und das Daten-Repo sind privat. Die Tokens liegen nur auf dem jeweiligen Gerät.
- DevWerk verbindet sich ausschließlich mit `api.github.com`. Es gibt kein Tracking und keine Werbung.
- Bei Verlust eines Geräts: Token auf GitHub löschen.
