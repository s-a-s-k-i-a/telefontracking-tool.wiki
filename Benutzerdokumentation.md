Dieses Benutzerhandbuch richtet sich an alle Anwender:innen, die das Telefontracking Tool im Tagesgeschäft nutzen. Es beschreibt die wichtigsten Funktionen aus Sicht von Mitarbeitenden sowie (Super-)Admins – verständlich, knapp und praxisnah.

---

### 🔐 Anmeldung und Rollen

#### Login

Rufe die Startseite des Tools im Browser auf (z. B. `https://deine-url.de/index.php`). Du wirst direkt zum Login-Formular weitergeleitet.

**Für die Anmeldung wird benötigt:**

- **Mitarbeiter-ID** (wird automatisch beim Anlegen generiert und in der Tabelle angezeigt)
- **Passwort** (wird vom Admin oder Super-Admin bei der Erstellung vergeben)

Die Kombination aus ID und Passwort muss exakt stimmen. Bei Falscheingabe erfolgt eine Fehlermeldung.

#### Rollenmodell

Es gibt drei Arten von Benutzer:innen:

- **Mitarbeiter**:
  - sehen und bearbeiten nur ihre eigenen Anrufe des aktuellen Tages
  - können keine anderen Nutzer:innen verwalten

- **Super-Admin (ID 1)**:
  - sieht sowohl alle nicht kategorisierten als auch alle bereits kategorisierten Anrufe, die sich derzeit in der Datenbank befinden
  - kann neue Mitarbeitende anlegen, bearbeiten oder löschen
  - kann Passwörter ändern und Adminrechte zuweisen oder entziehen

- **Mitarbeiter mit Adminrechten:**
  - kann alles was der Super-Admin kann, außer Adminrechte zuweisen und entziehen oder Mitarbeitende löschen

---

### 📞 Anrufübersicht verstehen

Nach erfolgreichem Login siehst du die **Anrufübersicht**. Sie besteht aus vier Tabellen:

- **Offene Anrufe**: Noch nicht kategorisierte Anrufe des heutigen Tages
- **Anrufe außerhalb der Geschäftszeiten**: Noch nicht kategorisierte Rückrufe
- **Bearbeitete Anrufe**: Bereits zugewiesene Anrufe des heutigen Tages mit Status, Datum und ggf. Bestellinfos
- **Erledigte Rückrufe**: Kategorisierte Anrufe außerhalb der Geschäftszeiten

Neue Anrufe werden automatisch erkannt und erscheinen innerhalb weniger Sekunden in der oberen Liste.

---

### 🟢 Anrufe kategorisieren

Klicke in der Zeile eines offenen Anrufs auf eine der Schaltflächen:

- `Beratung`
- `Einkauf`
- `Reklamation`
- `Sonstiges`

**Achtung:** Die Auswahl wird sofort gespeichert – **außer bei der Auswahl "Einkauf" oder "Sonstiges"**, dort wird ein Eingabedialog geöffnet.

---

#### Sonderfall: Einkauf

Bei Auswahl von „Einkauf“ erscheint ein Dialog mit zwei Pflichtfeldern:

- **Bestellnummer** (Pflichtfeld, darf nicht nur aus Leerzeichen bestehen)
- **Bestellsumme** in Euro (Pflichtfeld, Punkt oder Komma möglich, keine Leerzeichen-only-Eingabe)

➡️ Wenn eines der beiden Felder leer oder ungültig ist, wird der Dialog nicht verarbeitet. Du bekommst einen Hinweis angezeigt.

---

#### Sonderfall: Sonstiges

Bei Auswahl von „Sonstiges“ öffnet sich ein Dialog mit einem Textfeld:

- **Notiz** (Pflichtfeld, Eingabe darf nicht nur aus Leerzeichen bestehen)

---

### 🔄 Automatische Aktualisierung

Die Anruflisten werden alle **30 Sekunden automatisch aktualisiert**.

Ein Countdown zeigt die verbleibenden Sekunden bis zur nächsten Aktualisierung. Wenn ein anderer Nutzer denselben Anruf bereits bearbeitet hat, wird dieser automatisch aus deiner Liste entfernt.

---

### 📈 Google Analytics Integration

Folgende Events werden automatisch an Google Analytics gesendet:

- `call_status_set` – bei Auswahl eines Status (Beratung, Einkauf, Reklamation, Sonstiges)
- `conversion` – bei „Einkauf“ (inkl. Bestellnummer, Bestellsumme und Google Click ID, sofern vorhanden)
- `callback_processed` – bei Kategorisierung eines Anrufs außerhalb der Geschäftszeiten

---

### 👥 Super-Admin Funktionen

Nur sichtbar für den Super-Admin (ID 1):

- **Mitarbeiter anlegen:** Anrede, Vorname, Nachname, Passwort, optional Admin-Rechte
- **Mitarbeiter bearbeiten:** Änderungen an Name, Passwort, Adminstatus
- **Mitarbeiter löschen:** Entfernt den Datensatz vollständig

---

### 🧾 Tipps zur Dateneingabe

- **Telefonnummern** werden automatisch übermittelt – keine manuelle Eingabe nötig
- **Bestellsumme**: Punkt oder Komma erlaubt – Eingabe wird automatisch erkannt
- **Google Click ID (GCLID)** wird automatisch übernommen (falls vorhanden)
- Eingaben, die nur aus Leerzeichen bestehen, werden systemseitig abgelehnt

---

### ❓ Fehlermeldungen und Verhalten

- Erfolgreiche Aktionen werden **grün** bestätigt
- Fehlerhafte oder unvollständige Eingaben werden **rot** angezeigt
- Bei gleichzeitiger Bearbeitung desselben Anrufs wird ein Hinweis eingeblendet

---

### 📩 Support & Rückfragen

Bei Problemen oder Rückfragen:  
**Saskia Teichmann** – [[wp-studio.dev](https://wp-studio.dev/)](https://wp-studio.dev)

---

> Letzte Aktualisierung: April 2025