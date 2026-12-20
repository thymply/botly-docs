---
title: Welcome-Nachrichten
description: Neue Mitglieder automatisch in deinem Discord-Server begrüßen.
---

# Welcome-Nachrichten

Begrüße neue Mitglieder automatisch mit einer personalisierten Nachricht — im Willkommenskanal oder per DM.

## Einrichtung

1. Gehe zu **Discord** → Wähle deinen Server → **Willkommensnachrichten**
2. Wähle den **Willkommenskanal** (z.B. #willkommen)
3. Schreibe deine **Begrüßungsnachricht**
4. Wähle die **Zustellung** (siehe unten)
5. Optional: **Verabschiedungs-Nachricht** wenn jemand den Server verlässt
6. Speichern

## Vorschau und Testnachricht

Neben jedem Textfeld siehst du eine **Vorschau**, wie die Nachricht in Discord aussieht. Sie ändert sich sofort, während du tippst. Die Variablen setzt die Vorschau mit Beispielwerten ein, `{user}` erscheint als Erwähnung. Darüber steht, wohin die Nachricht geht: in welchen Kanal, als PN oder beides.

Unter den Textfeldern stehen die Variablen. Ein Klick fügt die Variable an der Stelle ein, an der dein Cursor steht.

Mit **Testnachricht senden** speichert Botly zuerst deine Einstellungen und schickt dann die Nachricht genau so, wie ein echtes neues Mitglied sie bekäme. Dabei gilt:

- Die Testnachricht nutzt **dich** als Mitglied: `{user}` und `{username}` sind dein Name. Du musst dafür mit deinem Discord-Konto im Server sein.
- Sie geht dorthin, wo du es eingestellt hast: in den Kanal, als PN an dich oder beides. Die Verabschiedung geht immer in ihren Kanal.
- Sie ist als **Test gekennzeichnet** (ein kurzer Hinweis unter der Nachricht) und benachrichtigt niemanden außer dir, auch keine Rollen und kein @everyone.
  Fehlt Botly im Kanal das Recht „Links einbetten“, steht der Hinweis als kleine Zeile unter dem Text. Passt er dort nicht mehr hin, fehlt er, und das Dashboard weist dich darauf hin.
- Sie funktioniert auch, wenn Begrüßung oder Verabschiedung noch ausgeschaltet sind.
- Du kannst höchstens alle 5 Sekunden eine Testnachricht senden. Eine Testnachricht als PN geht höchstens alle 30 Sekunden, über alle deine Server zusammen.

!!! note "Was die Vorschau nicht zeigt"
    `@Rolle` und `:emote:` löst erst der Bot in Discord auf, ebenso Formatierungen wie **fett**. Die Vorschau zeigt sie als Text. Die Testnachricht zeigt das echte Ergebnis.

!!! info "Länge"
    Discord nimmt höchstens **2000 Zeichen** an. Längere Texte lassen sich nicht speichern. Werden die Variablen beim Einsetzen so lang, dass die Nachricht über 2000 Zeichen kommt, meldet die Testnachricht das.

## Willkommenskarte

Auf Wunsch schickt Botly zur Begrüßung ein Bild mit: die Willkommenskarte mit Profilbild und Namen des neuen Mitglieds.

1. Schalte unter **Willkommenskarte** die Karte ein.
2. Wähle einen Hintergrund: **Nachtblau**, **Abendrot**, **Waldgrün** oder eine **eigene Farbe**. Mit Pro oder Premium kannst du auch ein **eigenes Bild** hochladen (PNG, JPEG oder WebP).
3. Bei einem eigenen Bild ziehst du es in der Vorschau an die richtige Stelle und stellst die **Vergrößerung** ein. Nach einem Klick auf die Vorschau geht das auch mit dem Mausrad oder mit Pfeiltasten, + und -.
4. Lege fest, ob das Profilbild **links** oder **mittig** steht, und passe Titel und Textzeile an.
5. Speichern.

!!! info "Nur im Kanal"
    Die Karte erscheint nur im Willkommenskanal, nicht in der Direktnachricht. Emojis zeigt die Karte nicht, in der Begrüßungsnachricht darüber gehen sie wie gewohnt.

Wechselst du von Pro zurück zu Free, bleibt dein Bild gespeichert. Bis du wieder Pro oder Premium hast, zeigt die Karte Nachtblau.

## Zustellung: Kanal, PN oder beides

| Einstellung | Was passiert |
|---|---|
| **Im Kanal** (Standard) | Die Nachricht erscheint im Willkommenskanal. |
| **Als PN an das neue Mitglied** | Das neue Mitglied bekommt die Nachricht als Privatnachricht (DM). |
| **Im Kanal und als PN** | Beides: einmal im Kanal, einmal als PN. |

Botly schickt genau **eine PN pro Beitritt**, an Bots nie. Hat ein Mitglied PNs von Servermitgliedern ausgeschaltet, kommt die PN nicht an. Dafür gibt es die Einstellung **„Wenn die PN nicht ankommt“**:

- **Still überspringen** (Standard): Es passiert nichts weiter.
- **Stattdessen im Kanal posten**: Die Nachricht erscheint dann im Willkommenskanal.

!!! tip "Servername in der PN"
    In einer PN sieht das Mitglied nicht automatisch, von welchem Server sie kommt. Nutze am besten `{server}` in deiner Nachricht.

## Variablen

| Variable | Beschreibung | Beispiel |
|----------|-------------|---------|
| `{user}` | @Mention des neuen Mitglieds | @CoolViewer |
| `{username}` | Name ohne Mention | CoolViewer |
| `{server}` | Server-Name | Thymply's Community |
| `{membercount}` | Aktuelle Mitgliederzahl | 1.234 |

### Beispiel

```
Willkommen {user} auf {server}! Du bist Mitglied Nr. {membercount}!
Schau dir unsere Regeln in #regeln an und hol dir deine Rollen in #rollen.
```

!!! tip "Leave-Nachricht"
    Die Verabschiedungs-Nachricht kann im selben oder einem anderen Kanal gepostet werden. Ausschalten kannst du sie nur mit dem Schalter neben **Verabschiedung**. Ein leeres Textfeld schaltet sie nicht aus: Beim Speichern setzt Botly dann den Standardtext ein.
