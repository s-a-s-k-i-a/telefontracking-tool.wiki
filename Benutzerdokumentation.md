## 📘 Benutzerhandbuch

### Telefontracking Tool

Dieses Benutzerhandbuch richtet sich an alle Anwender\:innen, die das Telefontracking Tool im Tagesgeschäft nutzen. Es beschreibt die wichtigsten Funktionen aus Sicht von Mitarbeitenden sowie (Super-)Admins – verständlich, knapp und praxisnah.

---

### 🔐 Anmeldung und Rollen

#### Login

Rufe die Startseite des Tools im Browser auf (z. B. `https://deine-url.de/index.php`). Du wirst direkt zum Login-Formular weitergeleitet.

**Für die Anmeldung wird benötigt:**

- **Mitarbeiter-ID** (wird automatisch beim Anlegen generiert und in der Tabelle angezeigt)
- **Passwort** (wird vom Admin oder Super-Admin bei der Erstellung vergeben)

Die Kombination aus ID und Passwort muss exakt stimmen. Bei Falscheingabe erfolgt eine Fehlermeldung.

#### Rollenmodell

Es gibt zwei Arten von Benutzer\:innen:

- **Mitarbeiter**:

  - sehen und bearbeiten nur ihre eigenen Anrufe des aktuellen Tages
  - können keine anderen Nutzer\:innen verwalten

- **Super-Admin (ID 1)**:

  - sieht sowohl alle nicht kategorisierten als auch alle bereits kategorisierten Anrufe, die sich derzeit in der Datenbank befinden
  - kann neue Mitarbeitende anlegen, bearbeiten oder löschen
  - kann Passwörter ändern und Adminrechte zuweisen oder entziehen
  - sieht alle Anrufe aller Nutzer\:innen
  - kann neue Mitarbeitende anlegen, bearbeiten oder löschen
  - kann Passwörter ändern und Adminrechte zuweisen oder entziehen

- **Mitarbeiter mit Adminrechten:** kann alles was der Super-Admin kann, außer Adminrechte zuweisen und entziehen oder Mitarbeitende löschen

---

### 📞 Anrufübersicht verstehen

Nach erfolgreichem Login siehst du die **Anrufübersicht**. Sie besteht aus zwei Tabellen:

- **Offene Anrufe**: Noch nicht kategorisierte Anrufe des heutigen Tages
- **Bearbeitete Anrufe**: Bereits zugewiesene Anrufe des heutigen Tages mit Status, Datum und ggf. Bestellinfos

Neue Anrufe werden automatisch erkannt und erscheinen innerhalb weniger Sekunden in der oberen Liste.

---

### 🟢 Anrufe kategorisieren

Klicke in der Zeile eines offenen Anrufs auf eine der Schaltflächen (**Achtung! Die Auswahl wird sofort gespeichert, außer bei der Auswahl "Einkauf".**):

- `Beratung`
- `Einkauf`
- `Reklamation`

Neben der sofortigen Speicherung , wird zusätzlich ein Google Analytics Event ausgelöst.

#### Sonderfall: Einkauf

Wenn du "Einkauf" auswählst, öffnet sich ein kleines Fenster (Dialog). Hier kannst du:

- die **Bestellnummer** eintragen
- die **Bestellsumme** erfassen (in Euro)

Beide Felder sind Pflichtangaben.

Nach dem Speichern erscheint der Eintrag in der unteren Tabelle.

---

### 🔄 Automatische Aktualisierung

Die Anruflisten werden alle **60 Sekunden automatisch aktualisiert**. Neue Anrufe erscheinen direkt oben in der Tabelle.

Ein Hinweis mit ⏳ zeigt an, wann die nächste Aktualisierung erfolgt.

Wenn ein anderer Mitarbeiter denselben Anruf schneller bearbeitet, verschwindet dieser automatisch aus deiner Liste. Du wirst benachrichtigt, falls du gerade an einem solchen Anruf gearbeitet hast.

---

### 📈 Google Analytics Integration

Sobald ein Anruf kategorisiert wird, sendet das Tool automatisch ein Event an Google Analytics. Folgende Ereignisse werden getrackt:

- `call_status_set` → Bei Auswahl eines Status (Beratung, Einkauf, Reklamation)
- `conversion` → Bei "Einkauf" mit zusätzlicher Übergabe von:
  - Google Click ID (sofern vorhanden)
  - Bestellwert
  - Bestellnummer

Diese Daten helfen später bei der Erfolgsauswertung von Marketing-Kampagnen.

---

### 👥 Super-Admin Funktionen

Nur sichtbar für den Super-Admin – diese Sektion befindet sich unterhalb der Anrufübersicht:

- **Mitarbeiter anlegen**: Formular mit Anrede, Vorname, Nachname, frei wählbares Passwort, Adminstatus (Checkbox)
- **Mitarbeiter bearbeiten**: Öffnet Dialog zur Änderung von Namen, Anrede, Passwort und Rolle
- **Mitarbeiter löschen**: Entfernt den Eintrag dauerhaft

Jede Aktion wird direkt verarbeitet. Erfolg oder Fehler werden in der Tabelle angezeigt.

---

### 🧾 Tipps zur Dateneingabe

- Telefonnummern werden automatisch über Matelso eingetragen – keine manuelle Eingabe nötig
- Bestellsumme kann mit Punkt oder Komma eingegeben werden – das System konvertiert automatisch
- Google Click ID (GCLID) wird mitgeliefert, wenn sie im Push enthalten ist
- Dialogfelder prüfen automatisch, ob beide Eingaben ausgefüllt sind (bei "Einkauf")

---

### ❓ Fehlermeldungen und Verhalten

- Bei Serverfehlern erscheint eine **rote Fehlermeldung** im Interface
- Bei Erfolg eine **grüne Bestätigung**
- Wenn du versuchst, denselben Anruf wie ein Kollege zu bearbeiten, wird dir das direkt mitgeteilt – der Dialog wird automatisch geschlossen

---

### 📩 Support & Rückfragen

Bei Problemen oder Unklarheiten wende dich an die entwickelnde Stelle:\
**Saskia Teichmann** – [[wp-studio.dev](https://wp-studio.dev/)](https://wp-studio.dev)

---

> Letzte Aktualisierung: März 2025