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
    Die Verabschiedungs-Nachricht kann im selben oder einem anderen Kanal gepostet werden. Lass sie leer um keine Nachricht zu senden.
