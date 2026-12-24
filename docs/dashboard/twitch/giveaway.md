---
title: Giveaway
description: Verlosungen im Chat durchführen — einrichten, Teilnehmer verwalten, Gewinner ziehen.
---

# Giveaway

Starte Verlosungen direkt aus dem Dashboard. Zuschauer nehmen per Keyword, einfach mit einer Nachricht im Chat oder mit dem richtigen Tipp auf eine Zahl teil, der Bot verkündet den Gewinner. Das Giveaway gilt für Twitch und YouTube (unter **YouTube Bot** → **Giveaway** findest du dieselbe Ansicht).

## Giveaway einrichten

Die Einrichtung hat drei Schritte.

1. **Typ** — Wähle die Art des Giveaways:
    - **Keyword**: Wer das Keyword im Chat schreibt, nimmt teil.
    - **Aktive Chatter**: Wer während des Giveaways im Chat schreibt, nimmt teil. Broadcaster, Moderatoren und eigene Bot-Konten nehmen bei dieser Art nicht teil.
    - **Zufallszahl**: Botly denkt sich eine Zahl aus. Wer sie zuerst im Chat schreibt, gewinnt. Broadcaster, Moderatoren und eigene Bot-Konten nehmen bei dieser Art nicht teil.
2. **Teilnehmer** — Lege fest, welche Userlevel teilnehmen dürfen: Zuschauer, Regular, VIP, Sub/Mitglied, Moderator. Alle sind vorausgewählt. Auf YouTube zählt ein Kanalmitglied als Sub, VIP gibt es dort nicht. Bei **Aktive Chatter** und **Zufallszahl** fehlt der Schalter für Moderatoren, dort steht stattdessen der Hinweis, wer nicht teilnimmt.
3. **Einstellungen**
    - **Keyword** — z. B. `!join` (Pflichtfeld, nur bei **Keyword**)
    - **Zahlenbereich** — **Von** und **Bis**, Standard 1 bis 100 (nur bei **Zufallszahl**). Erlaubt sind ganze Zahlen von 0 bis 1.000.000, der erste Wert kleiner als der zweite.
    - **Spammer entfernen** — Wer das Keyword 4-mal oder öfter schreibt, ist nicht mehr berechtigt (nur bei **Keyword**).
    - **Nur einmalige Gewinner** — Wer in diesem Stream schon gewonnen hat, kann nicht noch einmal gewinnen.
    - **Chat-Ansage** — Eröffnung, Schließen und Gewinner werden im Chat angesagt.

Unter **Erweiterte Einstellungen** findest du außerdem:

- **Glücks-Multiplikator je Userlevel** (×1 bis ×10) — es zählt der höchste Wert der Rollen, die ein Teilnehmer beim Beitritt hat. Bei **Zufallszahl** entfällt er.
- **Titel**, **Anzahl Gewinner** und **Dauer** (Minuten, 0 = bis du die Teilnahme schließt)
- **Antwortzeit des Gewinners** — so lange hat der Gewinner Zeit, im Chat zu antworten (Standard 60 Sekunden, 10 Sekunden bis 30 Minuten)
- **Plattform** — Twitch, YouTube oder Beide (**Zufallszahl** nur Twitch oder YouTube)
- die **Chat-Nachrichten** für Eröffnung, Beitritt, Schließen und Gewinner
- **Gewinner als Twitch-Ankündigung** hebt die Gewinner-Nachricht farbig hervor, in allen Plänen. Anfangs aus; YouTube sendet eine normale Nachricht.

Klicke auf **Giveaway starten**.

### Aktive Chatter

Bei dieser Art zählt jede Nachricht im Chat als Teilnahme. Gesammelt wird vom Start, bis du die Teilnahme schließt oder die Dauer abläuft. Wählst du **Aktive Chatter**, stellt Botly die **Dauer** auf 10 Minuten, wenn dort noch 0 steht.

- Der Bot bestätigt Teilnahmen nicht im Chat, die Chat-Nachricht für den Beitritt entfällt deshalb.
- Broadcaster, Moderatoren und eigene Bot-Konten nehmen nie teil. Das steht auch in der laufenden Ansicht.
- Glücks-Multiplikator, Ziehen, **Neu ziehen** und **Nur einmalige Gewinner** funktionieren wie beim Keyword.

### Zufallszahl

Beim Start zieht Botly eine geheime Zahl aus deinem Zahlenbereich. Wer sie zuerst in den Chat schreibt, gewinnt. Es gibt also kein **Gewinner ziehen**: Botly schließt die Teilnahme und sagt den Gewinner mit eingeschalteter **Chat-Ansage** im Chat an. Im Dashboard öffnest du ihn mit **Gewinner anzeigen**.

- **Nur eine Plattform:** Zufallszahl läuft auf Twitch oder auf YouTube, nicht auf **Beide**.
- **Falsche Tipps** bekommen keine Antwort im Chat. Pro Person zählt höchstens ein Tipp alle 10 Sekunden.
- **Wer nicht teilnimmt:** Broadcaster, Moderatoren und eigene Bot-Konten. Schreibt jemand die richtige Zahl, der nicht gewinnen kann (z. B. ein Moderator oder ein Zuschauer, der nicht berechtigt ist), zieht Botly still eine neue Zahl.
- **Die Zahl im Dashboard:** Sie bleibt verborgen, bis du auf **Zahl anzeigen** klickst. Nach **Neu ziehen** oder einem Kanalwechsel ist sie wieder verborgen. In Logs, Einstellungen und im Konfig-Export steht sie nie.
- **Teilnehmerliste:** Statt einer Spam-Zählung siehst du je Teilnehmer, wie viele Tipps er abgegeben hat.
- **Neu ziehen:** Botly zieht eine neue Zahl, öffnet die Teilnahme wieder und sagt die Eröffnung erneut an. Der bisherige Gewinner kann in dieser Runde nicht noch einmal gewinnen.
- **Platzhalter** für die Chat-Nachrichten: `{min}` (Untergrenze), `{max}` (Obergrenze) und `{number}` (gesuchte Zahl, für Schließen und Gewinner).

```
Bot:     🎉 Giveaway: Stream-Verlosung! Errate die Zahl zwischen 1 und 100 und schreib sie in den Chat!
Viewer1: 50
Viewer2: 42
Bot:     🎊 Viewer2 hat die Zahl 42 erraten! Herzlichen Glückwunsch!
```

## Während des Giveaways

- Die **Teilnehmerliste** zeigt jeden Teilnehmer mit Userlevel, darüber die Zählung „N Teilnehmer, N berechtigt“. Mit der Suche findest du einzelne Namen.
- Mit dem Schalter **Berechtigt** nimmst du einen Teilnehmer von der Ziehung aus oder holst ihn zurück.
- Bei **Beide** zeigt ein Kennzeichen, ob jemand über Twitch oder YouTube teilnimmt. Bei nur einer Plattform entfällt es.
- **Teilnahme schließen** beendet die Anmeldung. Läuft eine Dauer, schließt Botly sie automatisch.

```
Bot:     Giveaway gestartet! Schreibe !join um teilzunehmen!
Viewer1: !join
Bot:     Viewer1 nimmt teil!
```

!!! info "YouTube"
    Auf YouTube bestätigt der Bot Beitritte nicht einzeln im Chat. Eröffnung, Schließen und Gewinner werden auch dort angesagt.

## Gewinner ziehen

1. Klicke auf **Gewinner ziehen**. Die Teilnahme bleibt dabei offen, bis du sie schließt.
2. Der Gewinner-Dialog zeigt Name und Profilbild, auf Twitch auch, seit wann der Gewinner dir folgt, und zählt die Antwortzeit herunter.
3. Schreibt der Gewinner im Chat, erscheint seine Nachricht im Dialog mit **„Hat geantwortet nach …“**. Antwortet er erst nach Ablauf, steht dort zusätzlich **zu spät**; antwortet er gar nicht, zeigt der Dialog **Keine Antwort**.
4. Mit **Neu ziehen** ziehst du einen anderen Gewinner. Der vorige wird als „neu gezogen“ markiert und nicht noch einmal gezogen.

## Im Stream zeigen (ab Pro)

1. Öffne die Karte **Im Stream zeigen** und klicke auf **Link für OBS erzeugen**
2. Klicke auf **Link kopieren**
3. Füge in OBS unter **Quellen** eine Quelle vom Typ **Browser** hinzu und trage den Link bei **URL** ein. Breite und Höhe stehen direkt unter dem Link. Änderst du Schrift oder Inhalt der Anzeige, trage sie neu ein

Unter **Darstellung** stellst du Schriftgröße und Ausrichtung ein. Eigene Schrift und Farben gibt es mit Premium.

Die Anzeige ist nur zu sehen, solange ein Giveaway offen oder geschlossen ist. Den Namen des Gewinners blendest du mit **Gewinner anzeigen** ein oder aus.

!!! warning "Link nie zeigen"
    Wer den Link hat, kann deine Anzeige öffnen. Zeig ihn nicht im Stream und gib ihn nicht weiter.

## Abschließen oder Verwerfen?

Beide Knöpfe löschen die Teilnehmer und bringen dich zurück zur Einrichtung, deine Einstellungen bleiben als Vorschlag erhalten. Der Unterschied liegt bei den **Gewinnern**:

| | Abschließen | Verwerfen |
|---|---|---|
| Teilnehmer | gelöscht | gelöscht |
| Gewinner | bleiben gespeichert | werden gelöscht |
| Gedacht für | das normale Ende eines Giveaways | einen Fehlstart, z. B. Testziehung oder falsches Keyword |

Wichtig ist das nur mit **Nur einmalige Gewinner**: Nach **Abschließen** kann ein Gewinner in diesem Stream nicht noch einmal gewinnen, nach **Verwerfen** schon.

## Datenschutz

Gewinner und ihre Chat-Nachrichten im Gewinner-Dialog werden nach spätestens 7 Tagen gelöscht, die Teilnehmerliste spätestens 7 Tage nach dem letzten Beitritt. Jeder einzelne Eintrag wird spätestens 30 Tage nach der Teilnahme gelöscht. Nachrichten des Gewinners werden nur in den ersten 30 Minuten nach der Ziehung aufgezeichnet.

??? question "Kann ich nach dem Abschließen noch einen Gewinner ziehen?"
    Nein. Abschließen löscht die Teilnehmerliste. Ziehe den Gewinner vorher, gern auch nach **Teilnahme schließen**.
