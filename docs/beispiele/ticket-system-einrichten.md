---
title: Ticket-System in Discord einrichten
description: Schritt für Schritt ein Ticket-System für deinen Discord-Server einrichten. Mitglieder öffnen per Knopf ein privates Support-Ticket.
---

# Ticket-System in Discord einrichten

**Ziel:** Mitglieder deines Discord-Servers öffnen per Knopf ein privates Ticket, und dein Support-Team antwortet dort.

## Voraussetzungen

- Ein Botly-Konto mit **Pro** oder **Premium**. Im Free-Plan ist der Bereich **Tickets** gesperrt.
- Der Botly-Bot ist auf deinem Discord-Server ([Bot einladen](../integrationen/discord.md#bot-einladen)).
- Du bist Betreiber des Servers in Botly. Editoren sehen den Bereich **Tickets** nicht.
- In Discord gibt es:
    - einen Textkanal für die Knöpfe, z. B. `#support`
    - eine Kategorie für die Ticket-Kanäle, z. B. „Tickets“
    - einen Textkanal für die Protokolle, z. B. `#ticket-log`
    - eine Rolle für dein Support-Team
- Der Bot darf in der Ticket-Kategorie Kanäle anlegen (Recht „Kanäle verwalten“).

## Schritt für Schritt

### 1. Grundeinstellungen

1. Öffne auf der Startseite die Karte **Discord** und wähle deinen Server.
2. Klicke links auf **Tickets**.
3. Schalte **Ticket-System aktivieren** ein.
4. Wähle unter **Ticket-Kanal (Panel)** den Kanal für die Knöpfe.
5. Wähle unter **Ticket-Kategorie (Discord)** die Kategorie für die Ticket-Kanäle.
6. Wähle unter **Log-Kanal (Transcripts)** den Kanal für die Protokolle.
7. Lege unter **Max. offene Tickets pro User** fest, wie viele Tickets ein Mitglied gleichzeitig offen haben darf.
8. Wähle unter **Support-Rollen** die Rolle deines Teams und klicke auf **Hinzufügen**.
9. Optional: Wähle unter **Ticket-Admin-Rollen** Rollen, die jedes Ticket übernehmen und schließen dürfen.
10. Optional: Passe die **Begrüßungsnachricht** an. Variablen: `{user}`, `{category}`, `{ticket_number}`.
11. Klicke unten auf **Speichern**.

### 2. Kategorien prüfen

Beim ersten Speichern mit eingeschaltetem Ticket-System legt Botly vier Kategorien an: **Support**, **Bug-Report**, **Feature-Request** und **Allgemein**. Jede Kategorie wird ein Knopf.

1. Klicke links erneut auf **Tickets**. Die Kategorien stehen unter **Ticket-Kategorien**.
2. Bearbeite eine Kategorie mit **✎** oder lösche sie mit **✕**.
3. Für eine neue Kategorie klicke auf **+ Kategorie hinzufügen**. Fülle **Name**, **Emoji**, **Button-Farbe** und **Beschreibung** aus.
4. Optional: Klicke unter **Formular** auf **+ Feld hinzufügen**. Dann füllt das Mitglied beim Öffnen bis zu 5 Fragen aus.
5. Klicke im Dialog auf **Speichern**.

### 3. Panel senden

1. Klicke auf **Ticket-Panel senden**. Botly meldet „Ticket-Panel gesendet!“.
2. Im Ticket-Kanal steht jetzt eine Nachricht mit einem Knopf je Kategorie.
3. Teste es: Klicke in Discord auf einen Knopf. Botly legt einen privaten Kanal wie `ticket-0001` an.

Nur das Mitglied und die Support-Rollen sehen den Ticket-Kanal. Beim Schließen speichert Botly ein Protokoll im Log-Kanal.

## Häufige Fehler

| Problem | Lösung |
|---------|--------|
| „Ticket-Kanal nicht konfiguriert“ | Wähle den **Ticket-Kanal (Panel)** und klicke zuerst auf **Speichern**, dann auf **Ticket-Panel senden**. |
| „Keine Ticket-Kategorien erstellt“ | Lege mindestens eine Kategorie an. Oder schalte das Ticket-System ein und speichere, dann legt Botly die vier Standard-Kategorien an. |
| Mitglieder sehen „Das Ticket-System ist deaktiviert.“ | Der Schalter **Ticket-System aktivieren** ist aus, oder der Server hat keinen Betreiber mit Pro oder Premium mehr. |
| Mitglieder sehen „Fehler beim Erstellen des Tickets.“ | Das Mitglied hat schon die erlaubte Zahl offener Tickets. Oder der Bot darf in der Ticket-Kategorie keine Kanäle anlegen. |
| Neue Kategorie fehlt im Panel | Das Panel ändert sich nicht von selbst. Klicke erneut auf **Ticket-Panel senden**. Botly ersetzt das alte Panel. |

## Mehr dazu

- Alle Einstellungen, Formulare, Claim und Transcripts: [Ticket-System](../dashboard/discord/tickets.md)
- Variablen der Begrüßungsnachricht: [Variablen](../referenz/variablen.md)
