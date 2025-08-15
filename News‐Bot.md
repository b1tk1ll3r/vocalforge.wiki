# 📢 News-Bot – Funktionsübersicht & Ablauf

Der **News-Bot** ermöglicht es, kuratierte Nachrichten per Direktnachricht (DM) an interessierte Nutzer zu versenden.  
Nutzer müssen sich dafür **aktiv anmelden** (Opt-in). Admins können zusätzlich gezielt Empfänger hinzufügen.

---

## 🚀 Funktionsweise

### 1. Installation & Rechte
- **Bot-User** mit den Scopes:
  - `bot`
  - `applications.commands`
- **Erforderliche Berechtigungen** im Server:
  - `View Channels`
  - `Send Messages` (nur für Willkommens-Posts / Hinweise)
- **Privileged Intents:** *nicht erforderlich*  
  → Keine Erfassung von Nachrichteninhalten oder kompletten Mitgliederlisten.

---

### 2. Nutzer-Opt-in
Es gibt **zwei Wege**, um Nutzer in den Verteiler aufzunehmen:

#### a) Slash-Command `/subscribe`
- Nutzer ruft `/subscribe` auf.
- Bot speichert die **User-ID** und optional den Anzeigenamen in einer SQLite-Datenbank.
- Optional: Sofortige Willkommens-DM.

#### b) User-Kontext-Command *(nur Admins)*
- Admin klickt in der Memberliste mit Rechtsklick auf einen Benutzer → **Apps** → *„Zu Empfängern hinzufügen“*.
- Bot prüft, ob der ausführende Benutzer Admin-/Mod-Rechte (`Administrator` oder `Manage Guild`) besitzt.
- Falls ja: Ziel-User-ID wird in der Datenbank gespeichert.

---

### 3. Opt-out
- Slash-Command `/unsubscribe`
- Entfernt den Nutzer aus der Empfängerliste.
- Bestätigung als **ephemere Nachricht**.

---

### 4. Speicherung (SQLite)
Tabelle: `subscribers`
- `user_id` (PRIMARY KEY)
- `username`
- `added_at` (Zeitpunkt der Anmeldung)

---

### 5. Nachrichtenversand

#### a) Einzel-DM
- Über das Webinterface kann an eine einzelne User-ID eine Nachricht geschickt werden.

#### b) Bulk-DM
- Nachricht wird an **alle gespeicherten Empfänger** gesendet.
- Zwischen den Nachrichten wird ein Delay (ca. 1,2 s) eingehalten, um Rate-Limits zu vermeiden.
- Ergebnisübersicht mit Erfolgs- und Fehlversuchen.

---

### 6. Datenschutz & Sicherheit
- **Nur Admins** können andere Nutzer hinzufügen (via User-Kontext).
- Jeder Nutzer muss sich aktiv anmelden oder von einem Admin hinzugefügt werden.
- Abmeldung jederzeit per `/unsubscribe` möglich.
- Keine Speicherung von Nachrichteninhalten, nur User-IDs, Usernamen und Anmeldedatum.
- Bot benötigt keine Privileged Gateway Intents.

---

## ⚙️ Technische Details

### Haupt-Komponenten
- **discordgo** – Discord API Client
- **modernc.org/sqlite** – SQLite-Treiber ohne CGO
- **net/http** – Webinterface

### Command-Typen
- `/subscribe` & `/unsubscribe`: `ChatApplicationCommand`
- `Zu Empfängern hinzufügen`: `UserApplicationCommand` (nur für Admins sichtbar)

### Beispielablauf (User-Context-Command)
```mermaid
sequenceDiagram
    participant Admin
    participant Discord
    participant Bot
    Admin->>Discord: Rechtsklick auf User → Apps → "Zu Empfängern hinzufügen"
    Discord->>Bot: InteractionCreate Event
    Bot->>Bot: Prüft Admin-Rechte
    Bot->>SQLite: Speichert User-ID + Username
    Bot-->>Admin: Ephemere Bestätigung
