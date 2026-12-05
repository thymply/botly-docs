---
title: Twitch-Live-Meldung im Discord einrichten
description: Schritt für Schritt eine Twitch-Live-Benachrichtigung für deinen Discord-Server einrichten. Botly meldet automatisch, wenn ein Twitch-Kanal live geht.
---

# Twitch-Live-Meldung im Discord einrichten

**Ziel:** Botly schreibt automatisch eine Nachricht in einen Kanal deines Discord-Servers, sobald ein Twitch-Kanal live geht.

## Voraussetzungen

- Ein Botly-Konto. **Free** reicht für einen Twitch-Kanal je Discord-Server, ab **Pro** gibt es keine Grenze.
- Der Botly-Bot ist auf deinem Discord-Server ([Bot einladen](../integrationen/discord.md#bot-einladen)).
- Der Bot darf im Ziel-Kanal Nachrichten senden und Links einbetten.

Der Twitch-Kanal muss nicht dir gehören. Du kannst auch Kanäle von Freunden oder Team-Mitgliedern melden lassen.

## Schritt für Schritt

### 1. Standard-Kanal festlegen

1. Öffne auf der Startseite die Karte **Discord** und wähle deinen Server.
2. Klicke links auf **Live-Ankündigungen**. Der Reiter **Twitch** ist schon gewählt.
3. Wähle in der Karte **Standard-Einstellungen** unter **Standard-Kanal** den Discord-Kanal, z. B. `#live`.
4. Passe bei Bedarf die **Standard Live-Nachricht** an. Ein Klick auf eine Variable fügt sie ein.
5. Klicke unten auf **Speichern**.

### 2. Twitch-Kanal hinzufügen

1. Klicke unter **Überwachte Streamer** auf **+ Streamer hinzufügen**.
2. Tippe unter **Twitch-Username** den Namen des Kanals ein.
3. Klicke in der Trefferliste auf den richtigen Kanal.
4. Optional: Wähle unter **Individueller Kanal (optional)** einen anderen Discord-Kanal oder schreibe eine **Individuelle Live-Nachricht (optional)** nur für diesen Streamer. Leer lassen heißt: Botly nimmt den Standard.
5. Klicke im Dialog auf **Speichern**. Der Kanal steht jetzt in der Liste **Überwachte Streamer**.

### 3. Ergebnis

Geht der Kanal live, postet Botly die Nachricht mit Titel, Spiel und Link. Endet der Stream, bearbeitet Botly die Nachricht. Unter **Standard Offline-Nachricht** und **Nachricht löschen nach (Min., 0=nie)** stellst du ein, was danach passiert.

### Variablen der Live-Nachricht

| Variable | Inhalt |
|----------|--------|
| `{user}` | Anzeigename des Twitch-Kanals |
| `{channel}` | Login-Name des Twitch-Kanals |
| `{title}` | Stream-Titel |
| `{game}` | Aktuelle Kategorie |
| `{url}` | Link zum Stream |
| `{viewers}` | Zuschauerzahl beim Start |

Eine Rolle pingst du über den **@**-Button am Textfeld. Beispiel: `🔴 **{user}** spielt {game}: {title} {url}`

## Häufige Fehler

| Problem | Lösung |
|---------|--------|
| Es kommt gar keine Meldung | Prüfe, ob ein **Standard-Kanal** gewählt und mit **Speichern** gesichert ist. Ohne Kanal meldet Botly nichts. |
| Die Meldung kommt erst nach einigen Minuten | Botly prüft Twitch etwa alle 5 Minuten. Eine Verzögerung bis dahin ist normal. |
| „Bitte einen Kanal aus der Liste wählen“ | Du hast den Namen nur getippt. Klicke in der Trefferliste auf den Kanal. |
| Hinweis zum Upgrade mit „Limit erreicht (1/1)“ | Im Free-Plan gibt es einen Twitch-Kanal je Server. Lösche den alten Eintrag oder wechsle auf Pro. |
| Die Meldung fehlt in einem Kanal | Der Bot darf dort nicht schreiben. Gib der Botly-Rolle in Discord die Rechte „Nachrichten senden“ und „Links einbetten“. |

## Mehr dazu

- Alle Einstellungen, kombinierte Meldung für Twitch und YouTube, Live-Rolle: [Live-Ankündigungen](../dashboard/discord/live-ankuendigungen.md)
- YouTube-Stream melden: [YouTube-Live-Meldung im Discord einrichten](youtube-live-meldung-discord.md)
