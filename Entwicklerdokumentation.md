## 📘 Entwickler-Dokumentation  
### Telefontracking Tool

---

### 🔨 Einleitung
Das Telefontracking Tool ist eine eigenständige, serverseitige Web-App in PHP mit jQuery-Frontend und MySQL-Datenbank. 
Ziel: Erfassung, Anzeige und Kategorisierung von eingehenden Matelso-Telefonanrufen inkl. Conversion-Tracking über Google Analytics.

Die App ist auf Einfachheit und Erweiterbarkeit ausgelegt, mit einem klaren Fokus auf Lesbarkeit, Skalierbarkeit und minimalistische UI.

---

### 📁 Projektstruktur (Verzeichnisse & Dateien)

```
/actions/           -> serverseitige Endpunkte
  /call/            -> Anruf-Handling (fetch, update, mark)
  /staff/           -> Mitarbeiterverwaltung (create, edit, delete)
/includes/          -> zentrale PHP-Repositories, ENV-Handling
/public/
  /css/             -> styles.css (globales Styling)
  /js/              -> interface.js (Frontend-Logik), analytics_events.js (GA Events)
  /img/             -> logo.png
/templates/         -> layout.php (Wrapper), login_content.php, interface_content.php
/db.php             -> DB-Verbindung (verwendet load_env)
/index.php          -> Einstiegspunkt + Authentifizierung
/matelso-push.php   -> externe Matelso JSON-Schnittstelle
```

---

### 🚀 Setup & Installation

#### Voraussetzungen
- Webserver (Apache oder Nginx)
- PHP >= 7.4
- MySQL-Datenbank
- Schreibrechte im Projektordner

#### Schritt-für-Schritt

1. Projektverzeichnis auf Server kopieren
2. `.env` Datei im `/includes/`-Verzeichnis anlegen
   ```
   SUPER_ADMIN_PASSWORD=deinSuperPasswort
   ```
3. Öffne `/index.php` im Browser → Setup läuft automatisch beim ersten Aufruf:
   - Tabellen werden angelegt
   - Felder werden bei Bedarf automatisch erweitert
   - Super-User wird erzeugt (Name: SuperAdmin, Passwort aus `.env`)

4. Login mit Super-Admin, danach Anlage weiterer Mitarbeiter im Interface möglich

---

### 📊 Datenbankstruktur

#### Tabelle `calls`
- `id` (INT, Primary Key)
- `created_at` (DATETIME)
- `phone_number` (VARCHAR)
- `google_click_id` (VARCHAR)
- `status` (VARCHAR) – Beratung | Einkauf | Reklamation
- `order_number` (VARCHAR)
- `order_value` (DECIMAL)
- `call_taken_by` (INT, Staff-ID)
- `pushed_at` (DATETIME) – für GA

#### Tabelle `staff`
- `id` (INT, Primary Key)
- `firstname` (VARCHAR)
- `lastname` (VARCHAR)
- `title` (VARCHAR)
- `password` (VARCHAR, hashed)
- `is_admin` (BOOLEAN)

Die Datei `DatabaseSetup.php` wird automatisch beim ersten Seitenaufruf eingebunden (via `index.php`) und prüft:
- ob Tabellen vorhanden sind
- ob alle benötigten Felder existieren
- ob der Super-Admin bereits existiert

---

### 📞 Matelso Push API

#### Endpoint: `/matelso-push.php`
- HTTP-Methode: `POST`
- Content-Type: `application/json`
- Authentifizierung: GET-Parameter `key`

**Beispiel:**
```
POST /matelso-push.php?key=abc123
Content-Type: application/json

{
  "phone_number": "0123456789",
  "google_click_id": "123-abc"
}
```

Die Validierung erfolgt serverseitig über einen hartcodierten Key.
Erfolgreiche Calls werden mit Timestamp in `calls` gespeichert (Feld: `created_at`).

---

### 🔁 AJAX-Handling & Schnittstellen

Alle Anfragen im Interface erfolgen über AJAX (jQuery) gegen Endpunkte im Verzeichnis `/actions/`

#### Anrufhandling:
- `actions/call/fetch_calls.php` → gibt alle offenen und bearbeiteten Anrufe als JSON zurück
- `actions/call/update.php` → speichert Status, Order-Daten, Staff-ID
- `actions/call/mark_as_pushed.php` → vermerkt, dass der Anruf an GA übergeben wurde (pushed_at)

#### Mitarbeiterhandling:
- `actions/staff/create.php` → Anlage neuer User (nur durch SuperAdmin)
- `actions/staff/edit.php` → Bearbeiten von Titel, Namen, Passwort, Adminrechte
- `actions/staff/delete.php` → vollständiges Löschen

Alle Routen erwarten/liefern JSON.

---

### 🧠 JavaScript-Logik (interface.js)

#### Übersicht
- Delegiertes Eventhandling via `$(document).on(...)`
- Regelmäßiges Polling alle 60 Sekunden (`fetchAndRenderCalls()`)
- Live-Updates mit UI-Feedback und Ladeanzeige
- Kaufdialog bei Status "Einkauf" (inkl. Ordernummer und -wert)

#### Dialogvalidierung
- Eingabefelder: `#dialog-order-number`, `#dialog-order-value`
- Validierung auf clientseitige Korrektheit, inkl. Komma-/Punkt-Konvertierung

#### GA Integration (analytics_events.js)
- `trackCallStatus(status, gclid)` → bei Beratung, Einkauf, Reklamation
- `trackConversion(status, value, transaction_id, gclid)` → bei bestätigtem Einkauf

#### Hilfsfunktionen
- `showFeedbackRow()` → Erfolgs-/Fehlermeldungen inline in Tabellen
- `showNewCallNotification()` → Badge bei neuen Anrufen
- `startCountdown()` → Countdown zwischen Updates

---

### 🛡️ Sicherheit & Validierung

- Passwort-Hashes: `password_hash()` mit `PASSWORD_DEFAULT`
- Super-Admin-Passwort aus `.env`, nicht im Quellcode
- Zugriff auf `matelso-push.php` nur mit gültigem API-Key
- Serverseitige Validierung aller AJAX-Daten
- Kein direkter Zugriff auf `actions/*` ohne POST oder GET

---

### ✨ Erweiterbarkeit

Das Tool ist modular aufgebaut und lässt sich leicht erweitern, z. B.:
- neue Statusarten
- Filter-/Suchfunktionen im Interface
- weitere Google Analytics Events
- Exportfunktionen für Anrufdaten
- Mehrsprachigkeit via GET-Parameter oder Session

---

### 🧪 Testing & Debugging

- Jeder AJAX-Call gibt ein `success`-Flag zurück
- Fehler werden im Frontend visualisiert & in der Konsole geloggt
- GA-Funktionen mit `debug_mode: true` aktivierbar
- Optional: Logging für `matelso-push.php` in Datei oder DB

---

### ✅ Best Practices

- Snake_Case für PHP-Variablen
- Separation of Concerns: JS, CSS, PHP strikt getrennt
- UI: möglichst barrierearm, kontextbezogen und einfach
- keine Inline-Scripts oder Styles (Konvention)

---

### 📩 Kontakt & Wartung

Für Rückfragen, Erweiterungen oder Wartung bitte an die Entwicklerin wenden:
**Saskia Teichmann**  
Full Stack Web Developer – Spezialisiert auf WordPress & individuelle PHP-Tools  
🌐 wp-studio.dev

---

> Letzte Aktualisierung: März 2025

