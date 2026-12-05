---
title: YouTube-Live-Meldung im Discord einrichten
description: Schritt für Schritt eine YouTube-Live-Benachrichtigung für deinen Discord-Server einrichten. Botly meldet automatisch, wenn ein YouTube-Kanal live geht.
---

# YouTube-Live-Meldung im Discord einrichten

**Ziel:** Botly schreibt automatisch eine Nachricht in einen Kanal deines Discord-Servers, sobald ein YouTube-Kanal einen Livestream startet.

## Voraussetzungen

- Ein Botly-Konto. **Free** reicht für einen YouTube-Kanal je Discord-Server, ab **Pro** gibt es keine Grenze. Twitch und YouTube zählen getrennt.
- Der Botly-Bot ist auf deinem Discord-Server ([Bot einladen](../integrationen/discord.md#bot-einladen)).
- Der Bot darf im Ziel-Kanal Nachrichten senden und Links einbetten.
- Du kennst den @Handle (z. B. `@kanalname`) oder die Channel-ID (beginnt mit `UC`) des YouTube-Kanals.

## Schritt für Schritt

### 1. Standard-Kanal festlegen

1. Öffne auf der Startseite die Karte **Discord** und wähle deinen Server.
2. Klicke links auf **Live-Ankündigungen** und dann auf den Reiter **YouTube**.
3. Wähle in der Karte **Standard-Einstellungen** unter **Standard-Kanal** den Discord-Kanal, z. B. `#live`.
4. Passe bei Bedarf die **Standard Live-Nachricht** an. Ein Klick auf eine Variable fügt sie ein.
5. Klicke unten auf **Speichern**.

### 2. YouTube-Kanal hinzufügen

1. Klicke unter **Überwachte YouTube-Kanäle** auf **+ Kanal hinzufügen**.
2. Gib unter **YouTube @Handle oder Channel-ID** den Handle ein, z. B. `@kanalname`.
3. Klicke auf **Suchen** oder drücke Enter. Botly zeigt den gefundenen Kanal als Karte.
4. Klicke auf die Karte („Klicken zum Bestätigen“).
5. Optional: Wähle unter **Individueller Kanal (optional)** einen anderen Discord-Kanal oder schreibe eine **Individuelle Live-Nachricht (optional)**.
6. Klicke im Dialog auf **Speichern**. Botly meldet „YouTube-Kanal hinzugefügt!“.

### 3. Ergebnis

Startet der Kanal einen öffentlichen Livestream, postet Botly die Nachricht mit Titel und Link. Endet der Stream, bearbeitet Botly die Nachricht. Unter **Standard Offline-Nachricht** und **Nachricht löschen nach (Min., 0=nie)** stellst du ein, was danach passiert.

### Variablen der Live-Nachricht

| Variable | Inhalt |
|----------|--------|
| `{channel}` | Name des YouTube-Kanals |
| `{user}` | Name des YouTube-Kanals (wie `{channel}`) |
| `{title}` | Stream-Titel |
| `{url}` | Link zum Stream |
| `{viewers}` | Zuschauerzahl beim Start |

Eine Rolle pingst du über den **@**-Button am Textfeld.

## Häufige Fehler

| Problem | Lösung |
|---------|--------|
| Es kommt gar keine Meldung | Für YouTube braucht Botly immer einen **Standard-Kanal**, auch wenn du beim Kanal einen individuellen Kanal gewählt hast. Wähle ihn und klicke auf **Speichern**. |
| Der Stream ist nicht gelistet | Nicht gelistete Streams werden möglicherweise nicht angekündigt. Teste die Meldung mit einem öffentlichen Stream. |
| „Klicken zum Bestätigen“ beim Speichern | Du hast den Kanal gesucht, aber die Karte nicht angeklickt. Klicke auf die Karte und dann auf **Speichern**. |
| „Kein genauer Treffer. Drück Enter oder Suchen für die erweiterte Suche.“ | Klicke auf **Suchen** oder gib die Channel-ID (`UC…`) ein. |
| Die Meldung kommt erst nach einigen Minuten | YouTube meldet den Start an Botly, Botly verarbeitet die Meldungen etwa alle 5 Minuten. |
| Der Kanal steht blass in der Liste | Er ist pausiert. Klicke in der Zeile auf das Symbol **Aktivieren**. |
| Hinweis zum Upgrade mit „Limit erreicht (1/1)“ | Im Free-Plan gibt es einen YouTube-Kanal je Server. Lösche den alten Eintrag oder wechsle auf Pro. |

!!! tip "Twitch und YouTube zusammen"
    Streamst du gleichzeitig auf beiden Plattformen, kann Botly eine gemeinsame Meldung senden. Wie das geht, steht unter [Kombinierte Ankündigung](../dashboard/discord/live-ankuendigungen.md#kombinierte-ankundigung-twitch-youtube).

## Mehr dazu

- Alle Einstellungen und die Live-Rolle: [Live-Ankündigungen](../dashboard/discord/live-ankuendigungen.md)
- Twitch-Stream melden: [Twitch-Live-Meldung im Discord einrichten](twitch-live-meldung-discord.md)
