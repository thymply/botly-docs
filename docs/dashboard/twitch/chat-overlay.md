---
title: Chat-Overlay
description: Deinen Twitch-Chat mit einem Link als Browser-Quelle in OBS zeigen, samt Emotes, Abzeichen und Verzögerung.
---

# Chat-Overlay

Mit dem Chat-Overlay zeigst du deinen Twitch-Chat direkt im Stream. Du brauchst dafür nur einen Link, den du in OBS als Browser-Quelle einfügst.

!!! info "In allen Plänen"
    Das Chat-Overlay gibt es in jedem Plan, auch in Free. Nur eigene Schrift und Farben brauchen Pro oder Premium. Es zeigt nur den Twitch-Chat, nicht den von YouTube.

## Einschalten

1. Gehe zu **Twitch Bot** → **Chat-Overlay** (Gruppe **Streaming**)
2. Schalte **Chat-Overlay anzeigen** ein. Der Schalter wirkt sofort
3. Darunter erscheint **Dein Link für OBS**. Klicke auf **Link kopieren**

!!! warning "Link nie zeigen"
    Wer den Link hat, kann dein Overlay öffnen. Zeig ihn nicht im Stream und gib ihn nicht weiter. Im Dashboard siehst du deshalb nur die letzten vier Zeichen.

Erlaubt dein Browser das Kopieren nicht, öffnet sich der Dialog **Link von Hand kopieren**. Klicke dort auf **Link anzeigen** und kopiere den Link selbst. Achte darauf, dass er dabei nicht im Stream zu sehen ist.

## In OBS einrichten

1. Füge in OBS unter **Quellen** eine neue Quelle vom Typ **Browser** hinzu
2. Füge deinen Link bei **URL** ein. Gut passen Breite 500 und Höhe 700
3. Schiebe die Quelle an ihren Platz
4. Klicke in Botly auf **Testnachricht an OBS senden**

Die Testnachricht erscheint in OBS. Bist du gerade live, sehen sie auch deine Zuschauer.

Unter dem Link steht, ob alles läuft, zum Beispiel „Läuft in einer Quelle.“ Denselben Link kannst du in mehreren Szenen benutzen.

## Einstellungen

Unter **Darstellung** stellst du das Aussehen ein. Klicke danach auf **Speichern**. Die **Vorschau** zeigt Beispiele.

| Einstellung | Standard | Möglich |
|-------------|----------|---------|
| **Schriftgröße** | 24 px | 12 bis 72 px |
| **Höchstens sichtbare Nachrichten** | 15 | 5 bis 50 |
| **Hintergrund** | Durchsichtig | Durchsichtig oder Fläche hinter jeder Nachricht |
| **Emotes von BTTV und 7TV** | An | An oder aus |
| **Befehle ausblenden** | Aus | An oder aus. Nachrichten, die mit `!` beginnen, erscheinen dann nicht |
| **Antworten von Botly ausblenden** | Aus | An oder aus |

Unter **Erweitert** findest du:

| Einstellung | Standard | Möglich |
|-------------|----------|---------|
| **Verzögerung** | 2 s | Keine bis 10 s |
| **Nachrichten ausblenden nach** | Nie | Nie oder 5 bis 300 s |
| **Abzeichen vor dem Namen** | An | An oder aus |

### Eigene Schrift und Farben (ab Pro)

| Einstellung | Standard |
|-------------|----------|
| **Schriftart** | Systemschrift |
| **Textfarbe** | Weiß |
| **Farbe der Fläche** | Fast schwarz |
| **Deckkraft der Fläche** | 78 % (0 bis 100 %) |

Farbe und Deckkraft der Fläche wirken nur, wenn du bei **Hintergrund** die **Fläche hinter jeder Nachricht** gewählt hast.

Wechselst du zurück auf Free, läuft dein Chat-Overlay mit dem Standard-Aussehen weiter. Deine Werte bleiben gespeichert und gelten wieder, sobald du Pro oder Premium hast.

## Gelöschte Nachrichten und Verzögerung

Löschst du oder ein Mod eine Nachricht, verschwindet sie auch aus dem Overlay. Dasselbe gilt bei Timeout, Bann und wenn der ganze Chat geleert wird.

Mit der **Verzögerung** wartet Botly, bevor eine Nachricht erscheint. Was in dieser Zeit gelöscht wird, ist nie zu sehen.

!!! tip "Mehr Zeit zum Löschen"
    Haben deine Mods viel zu tun, stelle die Verzögerung höher, zum Beispiel auf 5 Sekunden.

Botly speichert die Nachrichten für das Overlay nicht. Lädst du die Quelle in OBS neu, startet sie leer und zeigt nur neue Nachrichten.

## Abzeichen und Emotes

- **Abzeichen:** Botly zeigt die Abzeichen aus Twitch, zum Beispiel für Streamer, Mods, VIPs und Abonnenten. Fehlt ein Bild, erscheint für diese Rollen ein schlichtes Zeichen.
- **Twitch-Emotes** erscheinen immer als Bild.
- **BTTV und 7TV:** Botly zeigt die Emotes deines Kanals und die allgemeinen Emotes als Bild. Ist der Schalter aus, steht dort nur der Name des Emotes. Ein neues Emote erscheint nach etwa 30 Minuten von selbst.

## Neuen Link erzeugen

War dein Link doch einmal zu sehen, klicke auf **Neuen Link erzeugen** und bestätige. Der alte Link funktioniert dann sofort nicht mehr. Trage den neuen danach in OBS ein.

Schaltest du das Chat-Overlay nur aus, bleibt dein Link erhalten. Die Quelle in OBS ist dann leer.

## Häufige Probleme

??? question "In OBS ist nichts zu sehen"
    Sieh im Dashboard unter dem Link nach, was dort steht:

    - **„Bereit, aber noch in keiner Quelle geöffnet“** — Füge den Link in OBS ein.
    - **„Botly ist noch nicht in deinem Twitch-Chat“** — Öffne **Bot-Konto** und verbinde deinen Kanal.
    - **„Twitch verlangt eine neue Anmeldung“** — Verbinde deinen Kanal neu.
    - **„Botly wartet noch auf die Freigabe von Twitch, gelöschte Nachrichten mitzubekommen“** — Das Overlay zeigt den Chat erst, wenn Botly auch Löschungen mitbekommt. Dauert das länger als ein paar Minuten, verbinde deinen Kanal unter **Bot-Konto** neu.
    - **„Botly ist gerade nicht erreichbar“** — Du musst nichts tun, das Overlay kommt von selbst zurück.

    Steht dort „Läuft in einer Quelle.“, ist die Verbindung in Ordnung. Sende dann eine Testnachricht.

??? question "Ich habe das Overlay wieder eingeschaltet, die Quelle bleibt leer"
    Das kann bis zu fünf Minuten dauern. Schneller geht es, wenn du die Quelle in OBS neu lädst.

??? question "Die Testnachricht kommt nicht an"
    Bei „Keine Quelle verbunden“ ist der Link in OBS noch nicht eingetragen. Das Chat-Overlay muss außerdem eingeschaltet sein. Zwischen zwei Tests wartest du kurz.

??? question "Nachrichten aus einem gemeinsamen Chat fehlen"
    Streamst du mit anderen im gemeinsamen Chat von Twitch, zeigt das Overlay nur Nachrichten aus deinem eigenen Kanal.

??? question "Können meine Editoren das Chat-Overlay einstellen?"
    Nein. Nur du als Kanal-Inhaber kannst es ansehen und ändern. Jeder Streamer hat genau einen Link.
