---
title: Countdown
description: Einmalige Countdowns per Chat-Befehl starten, mit Start- und Endnachricht.
---

# Countdown

Ein Countdown läuft einmal ab und meldet sich dann im Chat. Du startest ihn mit einem Chat-Befehl, zum Beispiel für eine Pause oder die Pizza im Ofen.

!!! info "Nur Twitch"
    Countdowns laufen nur im Twitch-Chat. Im Free-Plan sind bis zu 3 Countdowns möglich, ab Pro gibt es kein Limit. Die Voreinstellung zählt mit.

## Schnell starten

Botly bringt den Countdown **Allgemeiner Countdown** mit dem Befehl `!countdown` schon mit. Bei neuen Konten ist er aus.

1. Gehe zu **Twitch Bot** → **Countdown** (Gruppe **Streaming**)
2. Schalte **Allgemeiner Countdown** ein
3. Schreibe im Chat `!countdown 5 Pause`

```
Mia:  !countdown 5 Pause
Bot:  Mia hat einen Countdown gestartet: Pause (5 Min.)
      ... 5 Minuten später ...
Bot:  @Mia: Pause ist vorbei!
```

Diesen Countdown kannst du anpassen und ausschalten. Seinen Befehl kannst du nicht ändern, und löschen lässt er sich nicht.

## So funktioniert der Befehl

| Eingabe | Ergebnis |
|---------|----------|
| `!countdown 15 Pizza ist fertig` | 15 Minuten, mit deinem Text |
| `!countdown 15` | 15 Minuten, als Text dient der Name des Countdowns |
| `!countdown Pause` | Standard-Dauer, mit deinem Text |
| `!countdown` | Standard-Dauer, als Text dient der Name des Countdowns |

Die Zahl steht immer direkt nach dem Befehl und bedeutet Minuten. Erlaubt sind ganze Zahlen von 1 bis 1440. Passt die Zahl nicht, startet kein Countdown und Botly nennt im Chat den erlaubten Bereich.

## Eigenen Countdown anlegen

1. Klicke auf **+ Neuer Countdown**
2. Fülle die Felder aus
3. Klicke auf **Speichern**

| Feld | Beschreibung |
|------|-------------|
| **Name** | Pflichtfeld, z. B. „Pizza Timer“ |
| **Chat-Befehl** | Befehl ohne `!`. Bleibt das Feld leer, bildet Botly ihn aus dem Namen |
| **Standard-Dauer (Minuten)** | Gilt, wenn im Chat keine Zahl steht. 1 bis 1440, vorgewählt sind 10 |
| **Startnachricht** | Kommt sofort beim Start |
| **Endnachricht** | Kommt, wenn die Zeit um ist |
| **Wer darf den Countdown starten?** | Moderator+ (vorgewählt), VIP+, Regular+, Subscriber+ oder Jeder |
| **Senden als** | Wer die Nachrichten schreibt: Standard, Streamer, Eigener Bot oder myBotly |
| **Countdown aktiviert** | Aus = der Befehl reagiert nicht |

Start- und Endnachricht dürfen je 500 Zeichen lang sein. Emotes fügst du über die Emote-Auswahl am Feld ein.

### Variablen

| Variable | Bedeutung |
|----------|-----------|
| `{user}` | Wer den Countdown gestartet hat |
| `{duration}` | Dauer in Minuten |
| `{text}` | Text nach dem Befehl, sonst der Name des Countdowns |

## Gut zu wissen

- **Mehrere gleichzeitig:** Du kannst mehrere Countdowns nebeneinander laufen lassen, auch denselben mehrmals.
- **Kein Abbrechen:** Einen laufenden Countdown kannst du nicht stoppen.
- **Neustart:** Startet der Bot neu, zum Beispiel bei einem Update, gehen laufende Countdowns verloren. Starte sie dann noch einmal.
- **Name schon vergeben:** Gibt es einen eigenen Command mit demselben Namen, startet der Countdown nicht, solange der Command an ist. Botly weist dich vor dem Speichern darauf hin.

!!! tip "Nachricht regelmäßig senden?"
    Ein Countdown läuft nur einmal. Für wiederkehrende Nachrichten nutze einen [Timer](timer.md).

## Häufige Fragen

??? question "Der Befehl reagiert nicht"
    Prüfe, ob der Countdown eingeschaltet ist und ob du ihn starten darfst (**Wer darf den Countdown starten?**). Sieh auch nach, ob es unter **Commands** einen Befehl mit demselben Namen gibt.

??? question "Dürfen Editoren Countdowns bearbeiten?"
    Ja, mit dem Recht **Countdown**. Rechte vergibst du unter [Editoren](editoren.md).
