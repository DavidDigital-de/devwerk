# DevWerk – Entwicklungszentrale

**Version 1.0.0 · Build 1 · 10.12.2026** · ein Tool von david.digital

DevWerk dokumentiert alle Apps und Spiele an einem Ort: Projektakten, Ideenpool (global und je App), Aufgaben, Bugs, Releaseplan, Versionshistorie und Feedback.

**Ohne eigenen Server.** DevWerk ist eine Web-App (PWA). Die Daten liegen lokal auf dem Gerät und werden über ein **privates GitHub-Repository** zwischen Handy und PC synchronisiert. Zusätzlich liest DevWerk deine Projekt-Repos aus: Commits, Version aus dem Code, Releases, Tags, Pull Requests und auf Wunsch Issues.

---

## Inhalt des Pakets

| Datei | Zweck |
|---|---|
| `index.html` | Die komplette App |
| `manifest.webmanifest`, `sw.js` | Installierbar als App, offline nutzbar |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | App-Symbole |
| `fonts/` | Schrift Inter (OFL-Lizenz) |
| `CHANGELOG.md` | Versionshistorie |

---

## Einrichtung (einmalig, ca. 10 Minuten)

### 1. App-Repo anlegen und veröffentlichen (GitHub Pages)

1. Auf GitHub ein neues Repo anlegen, z. B. **`DavidDigital-de/devwerk`**.
2. Den Inhalt dieses ZIPs hochladen (alle Dateien und den Ordner `fonts`).
3. Im Repo: **Settings → Pages → Branch: main / root → Save**.
4. Nach etwa einer Minute ist DevWerk erreichbar unter **https://daviddigital-de.github.io/devwerk/**.

> Das App-Repo enthält **keine Daten**, nur den Programmcode. Es darf öffentlich sein. Für Pages bei einem privaten Repo brauchst du GitHub Pro.

### 2. Daten-Repo anlegen (privat)

Ein zweites Repo anlegen, z. B. **`DavidDigital-de/devwerk-daten`**:
- Sichtbarkeit: **Private**
- Haken bei „Add a README file“ setzen

Hier speichert DevWerk die Datei `devwerk-daten.json`. Jede Synchronisation ist ein Commit, deshalb hast du automatisch eine komplette Änderungshistorie.

### 3. Tokens erstellen

GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**

| Einstellung | Wert |
|---|---|
| Resource owner | dein Konto, z. B. `DavidDigital-de` |
| Repository access | All repositories |
| Contents | **Read and write** (nötig für das Daten-Repo) |
| Issues | Read |
| Pull requests | Read |
| Metadata | Read (wird automatisch gesetzt) |
| Expiration | z. B. 1 Jahr |

Für das zweite Konto (**Benlukan**) dasselbe noch einmal. Dort reicht bei Contents auch „Read-only“, wenn das Daten-Repo bei DavidDigital-de liegt.

### 4. DevWerk verbinden – auf PC **und** Handy

1. DevWerk öffnen → **Integrationen**.
2. **GitHub-Konten:** Konto + Token eintragen → „Konto hinzufügen“ (für beide Konten).
3. **Daten-Repository:** `DavidDigital-de/devwerk-daten` eintragen, Gerätename vergeben (PC / Handy) → „Speichern & verbinden“.
4. Auf dem ersten Gerät: **Daten & Einstellungen → Startbestand laden** (19 Projekte).
5. **Repos verknüpfen:** „Repos laden“ und jedem Projekt sein Repo zuordnen. Neue Repos lassen sich direkt als App anlegen.
6. Installieren: Handy (Chrome) → Menü → **„App installieren“** · PC (Chrome/Edge) → Installieren-Symbol in der Adressleiste.

---

## So funktioniert die Synchronisation

- **Zwischen den Geräten:** Jede Änderung wird sofort lokal gespeichert und nach 2–3 Sekunden ins Daten-Repo geschrieben. Beim Öffnen, beim Zurückkehren in die App und jede Minute holt DevWerk die Änderungen der anderen Geräte.
- **Gleichzeitige Änderungen** werden pro Eintrag zusammengeführt, der zuletzt geänderte Eintrag gewinnt. Gelöschte Einträge bleiben gelöscht.
- **Offline** geht nichts verloren, die Synchronisation wird nachgeholt.
- **Projekt-Repos** werden beim Start und danach alle 30 Minuten abgefragt (einstellbar). Den Abgleich kannst du auch per Knopf auslösen:
  - Commits (die letzten 20) → Projektakte, Dashboard, Aktivitäten
  - Version und Build aus `pubspec.yaml` (Flutter), `package.json`, Unity-`ProjectSettings.asset` oder `version.json`
  - GitHub-Releases → Versionshistorie. Ein geplantes Release mit gleicher Versionsnummer wird automatisch als veröffentlicht markiert.
  - Optional Issues: Label `bug` → Bug, sonst → Aufgabe. Wird das Issue geschlossen, wird der Eintrag automatisch erledigt.

## Sicherheit

- Tokens bleiben nur auf dem jeweiligen Gerät (Browser-Speicher) und werden **nicht** synchronisiert.
- DevWerk verbindet sich ausschließlich mit `api.github.com`. Es gibt kein Tracking und keine Werbung.
- Wird ein Gerät verloren: Token auf GitHub unter „Fine-grained tokens“ löschen.

## Backup

**Daten & Einstellungen → Backup exportieren** speichert alles als JSON-Datei. Beim Import werden die Daten zusammengeführt, es wird nichts überschrieben. Zusätzlich enthält das Daten-Repo die komplette Historie.

## Geplant

- Google Play Console (Bewertungen, Veröffentlichungsstatus) über eine GitHub Action
- App Store Connect
