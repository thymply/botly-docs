---
title: Befehle von Nightbot zu Botly mitnehmen
description: Schritt für Schritt Nightbot-Befehle, Timer, Regulars und Spamschutz in Botly importieren, ohne sie neu anzulegen.
---

# Befehle von Nightbot zu Botly mitnehmen

**Ziel:** Du übernimmst deine Befehle aus Nightbot mit wenigen Klicks in Botly, dazu auf Wunsch Timer, Regulars und Spamschutz.

## Voraussetzungen

- Ein Botly-Konto. Der Import ist in **Free** enthalten.
- Dein Twitch-Kanal ist mit Botly verbunden ([Erster Bot](../erste-schritte/erster-bot.md)).
- Du kannst dich bei Nightbot mit dem Konto anmelden, in dem deine Befehle liegen.

## Schritt für Schritt

### 1. Nightbot verbinden

1. Öffne **Twitch Bot** und klicke links unter **Einstellungen** auf **Import**.
2. Klicke in der Karte **Nightbot** auf **Mit Nightbot verbinden**.
3. Nightbot fragt, ob Botly deine Daten lesen darf. Bestätige den Zugriff.
4. Botly bringt dich zurück zu **Import**. In der Karte **Nightbot** steht jetzt **Verbunden**.

### 2. Vorschau prüfen

1. Klicke in der Karte **Nightbot** auf **Import-Vorschau**.
2. Wähle unter **Plattform-Zuordnung**, wo die Befehle gelten sollen: **Twitch**, **YouTube** oder **Twitch + YouTube**. Im YouTube-Chat antworten die Befehle nur, wenn dein YouTube-Chat-Bot läuft. Den gibt es ab **Pro**.
3. Prüfe die Liste **Commands gefunden**. Entferne den Haken bei Befehlen, die du nicht brauchst.
4. Prüfe die Liste **Timer gefunden** auf dieselbe Weise.
5. Bei **Regulars gefunden** gibt es einen Haken für alle Regulars zusammen. Entferne ihn, wenn du keine Regulars übernehmen willst.
6. Optional: Setze den Haken bei **AutoMod-Einstellungen**. Wähle daneben das Ziel und ob Botly **Bestehende behalten** oder **Bestehende überschreiben** soll.

### 3. Importieren

1. Klicke auf **Ausgewählte importieren**.
2. Botly zeigt, wie viele Befehle, Timer und Regulars übernommen wurden.
3. Öffne **Twitch Bot** → **Commands** und prüfe die neuen Befehle.

Botly wandelt Nightbot-Variablen wie `$(user)` oder `$(uptime)` dabei in Botly-Variablen wie `{user}` und `{uptime}` um. Die ganze Liste steht unter [Bot-Import](../dashboard/twitch/import.md#variablen-konvertierung).

## Häufige Fehler

| Problem | Lösung |
|---------|--------|
| Ein Befehl fehlt nach dem Import | Gibt es in Botly schon einen Befehl mit demselben Namen, überspringt Botly ihn und überschreibt nichts. Benenne einen der beiden um und importiere erneut. Befehle mit dem Namen eines Botly-Standardbefehls (`!commands`, `!title`, `!game`, `!uptime`, `!followage`, `!accountage`, `!watchtime`, `!permit`) zeigt die Vorschau gar nicht und importiert sie nicht. Diese Befehle bringt Botly selbst mit. |
| Ein Befehl ist nach dem Import ausgeschaltet | Botly kann ihn nicht sicher übernehmen. Das gilt für Befehle mit `$(eval …)` (Botly führt keinen fremden Code aus), mit den Nightbot-Variablen für YouTube, Abonnenten-Zahl, Song, aktuellen Song, Follower-Zahl oder Zuschauerzahl, mit Vorlagen in doppelten geschweiften Klammern und ohne Text. Passe den Text von Hand an und schalte den Befehl ein. |
| Warnsymbol in der Vorschau | Der Befehl braucht einen prüfenden Blick. Ein Grund sind Variablen, die Botly nicht kennt: Sie bleiben als Text stehen, die Zeile darunter nennt sie. Das Symbol erscheint auch bei Zufallswerten, Uhrzeit, Countdown, Countup oder Datum. Dort fehlt oft eine Hinweiszeile. Prüfe solche Befehle nach dem Import. |
| „Nightbot-Verbindung abgebrochen.“ | Du hast den Zugriff bei Nightbot nicht bestätigt. Klicke erneut auf **Mit Nightbot verbinden**. |
| Statt des Knopfs steht „Nightbot OAuth ist nicht konfiguriert“ | Die Verbindung ist auf diesem Botly-Server nicht eingerichtet. Nutze **Datei hochladen (JSON)**, wenn du eine Nightbot-Datei hast. Dann übernimmt Botly nur die Befehle. |
| Regulars oder AutoMod lassen sich nicht anhaken („Editor-Recht fehlt“) | Du arbeitest als Editor im Kanal einer anderen Person. Bitte den Kanalinhaber um das Recht **Regulars** bzw. **Auto-Mod**. |

## Mehr dazu

- Alle Quellen, Variablen und Berechtigungsstufen: [Bot-Import](../dashboard/twitch/import.md)
- Befehle bearbeiten: [Commands](../dashboard/twitch/commands.md)
