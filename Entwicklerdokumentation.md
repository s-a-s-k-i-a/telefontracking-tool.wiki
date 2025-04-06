### 🔨 Einleitung

Das Telefontracking Tool ist eine eigenständige, serverseitige Web-App in PHP mit jQuery-Frontend und MySQL-Datenbank.
Ziel: Erfassung, Anzeige und Kategorisierung von eingehenden Matelso-Telefonanrufen inkl. Conversion-Tracking über Google Analytics.

Die App ist auf Einfachheit und Erweiterbarkeit ausgelegt, mit einem klaren Fokus auf Lesbarkeit, Skalierbarkeit und minimalistische UI.

---

### 📁 Projektstruktur (Verzeichnisse & Dateien)

```
/actions/           -> serverseitige Endpunkte
  /call/            -> Anruf-Handling (fetch_calls, update, mark_as_pushed, reset)
  /staff/           -> Mitarbeiterverwaltung (create, edit, delete)
/includes/          -> zentrale PHP-Repositories, ENV-Handling, DB-Setup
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

2. `.env` Datei im `/includes/`-Verzeichnis anlegen:

   ```
   SUPER_ADMIN_PASSWORD=deinSuperPasswort
   ```

3. Öffne `/index.php` im Browser → Das Tool führt beim ersten Aufruf ein Setup durch:

   - Anlage der Datenbanktabellen `calls` und `staff`, sofern nicht vorhanden
   - Prüfung auf fehlende Felder (Schema-Erweiterung)
   - Erzeugung eines Super-Admins mit ID 1

4. Login mit Super-Admin, danach Anlage weiterer Mitarbeitenden im Interface

---

### 📊 Datenbankstruktur

#### Tabelle `calls`

- `id` (INT, Primary Key)
- `created_at` (DATETIME)
- `phone_number` (VARCHAR)
- `google_click_id` (VARCHAR)
- `status` (VARCHAR) – Beratung | Einkauf | Reklamation | Sonstiges
- `order_number` (VARCHAR)
- `order_value` (DECIMAL)
- `note` (TEXT) – für Kategorie "Sonstiges"
- `is_after_hours` (BOOLEAN)
- `call_taken_by` (INT, Staff-ID)
- `processed_at` (DATETIME) – Zeitstempel der Kategorisierung
- `pushed_to_analytics` (BOOLEAN)

#### Tabelle `staff`

- `id` (INT, Primary Key)
- `firstname` (VARCHAR)
- `lastname` (VARCHAR)
- `title` (VARCHAR)
- `password` (VARCHAR, hashed)
- `is_admin` (BOOLEAN)

Die Tabellenstruktur wird in `DatabaseSetup.php` geprüft und bei Bedarf ergänzt. Neue Felder wie `processed_at`, `note`, `is_after_hours` werden automatisch angelegt, falls nicht vorhanden.

---

### 📞 Matelso Push API

#### Endpoint: `/matelso-push.php`

- HTTP-Methode: `POST`
- Content-Type: `application/json`
- Authentifizierung: GET-Parameter `key`

**Beispiel:**

```json
POST /matelso-push.php?key=abc123
Content-Type: application/json

{
  "phone_number": "0123456789",
  "google_click_id": "123-abc"
}
```

Die Validierung erfolgt serverseitig über einen vordefinierten Key. Erfolgreiche Anrufe werden mit Timestamp und Flag `is_after_hours` gespeichert. Die Entscheidung, ob ein Anruf außerhalb der Geschäftszeiten liegt, wird direkt in `matelso-push.php` anhand von Uhrzeit/Wochentag getroffen.

---

### ⏰ Cache Busting

Die Datei `helpers.php` enthält Hilfsfunktionen zur Versionierung von statischen Assets (CSS/JS), um Cache-Probleme bei UI-Änderungen zu vermeiden.

Beispiel in `layout.php`:

```php
<link href="/public/css/styles.css?v=<?= auto_version('/public/css/styles.css') ?>" rel="stylesheet">
```

---

### 🔁 AJAX-Handling & Schnittstellen

#### Anrufhandling:

- `actions/call/fetch_calls.php` → liefert getrennt nach:

  - offene Anrufe (innerhalb der Geschäftszeiten)
  - Rückrufe (außerhalb der Geschäftszeiten)
  - bearbeitete Anrufe (status != null)
  - erledigte Rückrufe

- `actions/call/update.php` → verarbeitet alle Status-Änderungen mit Validierung:

  - Pflichtfelder: Bestellnummer & -wert bei "Einkauf", Notiz bei "Sonstiges"
  - Speicherung von `call_taken_by`, `status`, `order_number`, `order_value`, `note`
  - automatisches Setzen von `processed_at`

- `actions/call/mark_as_pushed.php` → aktualisiert das Feld `pushed_at`

- `actions/call/reset.php` → setzt alle Statuswerte in `calls` zurück und löscht zugehörige Felder (`status`, `call_taken_by`, `order_number`, `order_value`, `note`, `processed_at`, `pushed_to_analytics`)

#### Mitarbeiterhandling:

- `actions/staff/create.php` → Anlage neuer Mitarbeitenden
- `actions/staff/edit.php` → Bearbeiten von Namen, Passwort, Adminstatus
- `actions/staff/delete.php` → Entfernen von Mitarbeitenden

---

### 🧠 JavaScript-Logik (`interface.js`)

#### Übersicht

- Delegiertes Eventhandling via `$(document).on(...)`
- Intervallgesteuertes Abrufen via `fetchAndRenderCalls()`
- Kategorien-Auswahl: Beratung, Einkauf, Reklamation, Sonstiges
- Kaufdialog → Pflichtfelder: Bestellnummer, Bestellwert
- Sonstiges-Dialog → Pflichtfeld: Notiz

#### Validierungslogik

- Felder werden per `.trim()` geprüft (keine Leerzeichen-only Eingabe)
- `#confirm-dialog` wird nur bei gültiger Eingabe aktiviert

#### GA-Integration (`analytics_events.js`)

- `trackCallStatus(status, gclid)`
- `trackConversion(status, value, transaction_id, gclid)`
- `trackCallbackProcessed(status, gclid)` (für Rückrufe)

---

### 🛡️ Sicherheit & Validierung

- Passwort-Hashes per `password_hash()`
- Login mit ID und Passwort über `password_verify()`
- API-Key-Prüfung bei `/matelso-push.php`
- Pflichtfeldprüfung serverseitig in `update.php`
- SQL-Injectionschutz durch Prepared Statements

---

### ✨ Erweiterbarkeit

- Export als CSV/Excel
- Filter (Datum, Mitarbeiter, Status)
- Rechteverwaltung (z. B. Nur-Lese-Zugänge)
- Dark Mode / konfigurierbare UI

---

### 🧪 Testing & Debugging

- Alle AJAX-Responses liefern JSON mit `success`-Flag und optional `error`
- Fehler werden im Frontend visualisiert und in der Konsole geloggt
- GA mit optionalem Debug-Modus aktivierbar

---

### ✅ Best Practices

- Snake\_Case für PHP-Variablen
- Funktionale Trennung in `/actions`, `/includes` und Templates
- Kein Inline-JS oder Styles
- Vollständig JS-delegiertes Eventhandling (kompatibel mit dynamischen Inhalten)
- Automatische Feldprüfung bei Setup

---

> Letzte Aktualisierung: April 2025

