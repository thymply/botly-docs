---
title: AutoMod (Twitch)
description: Automatische Chat-Moderation — Spam, Links, Caps, Emotes und mehr filtern.
---

# AutoMod (Twitch)

AutoMod schützt deinen Chat automatisch vor Spam, unerwünschten Links, Caps-Lock und mehr. Alle Filter sind auf einen Blick konfigurierbar — mit Aktionen und Ausnahmen pro Filter.

!!! tip "Schritt-für-Schritt-Anleitung"
    [AutoMod für Twitch und YouTube einrichten](../../beispiele/automod-einrichten.md)

## Übersicht

| Filter | Was wird erkannt | Standard (neue Konten) |
|--------|-----------------|----------|
| **Caps-Filter** | Zu viele Großbuchstaben | Aus |
| **Emote-Filter** (Pro/Premium) | Emote-Spam | Aus |
| **Spam-Filter** | Nachrichtenflut | Aus |
| **Link-Filter** | URLs ohne Whitelist | Aus |
| **Duplikat-Filter** (Pro/Premium) | Dieselbe Nachricht mehrfach hintereinander | Aus |
| **Zeichen-Wiederholung** (Pro/Premium) | Zu viele gleiche Zeichen hintereinander | Aus |
| **Symbol-Filter** (Pro/Premium) | Zu viele Sonderzeichen in einer Nachricht | Aus |

!!! note "Neue Konten starten mit allen Filtern aus"
    Bei neuen Konten sind alle AutoMod-Filter ausgeschaltet, auch der Spam-Filter. Schalte die Filter, die du brauchst, einzeln ein. Bestehende Konten behalten ihre bisherigen Einstellungen.

### Voreinstellungen

Mit **Locker**, **Standard** und **Streng** oben im Bereich füllst du die Felder aller Filter auf einmal mit passenden Werten: Schalter, Grenzwerte, Aktion und Ausnahme. Die Wahl ändert nur die Felder auf der Seite; gültig wird sie erst, wenn du **Speichern** klickst, und du kannst jeden Wert danach noch anpassen. Hast du ungespeicherte Änderungen, fragt Botly vorher nach. Lautlos-Modus, eigene Warnungen, Whitelist, Wortliste und `!permit` bleiben unverändert, ebenso Filter, die dein Tarif nicht freischaltet.

Alle Filter werden in einem 2-Spalten Grid angezeigt — alles gleichzeitig sichtbar, kein Aufklappen nötig.

### Aktionen pro Filter

Jeder Filter hat eine eigene Aktionsauswahl (Segmented Control):

| Aktion | Beschreibung |
|--------|-------------|
| **Löschen** | Nachricht wird sofort gelöscht |
| **30s** | 30 Sekunden Timeout |
| **5m** | 5 Minuten Timeout |
| **10m** | 10 Minuten Timeout |

### Ausnahmen pro Filter

Jeder Filter hat eine Ausnahme-Stufe. User auf oder über diesem Level werden ignoriert:

```
Alle → Subscriber → VIP → Moderator
```

Moderatoren und Broadcaster werden immer ausgenommen.

## Caps-Filter

| Einstellung | Standard |
|------------|---------|
| Max. Großbuchstaben (Slider) | 70% |
| Min. Nachrichtenlänge | 10 Zeichen |
| Aktion | 5m |
| Ausnahme ab | VIP |

## Emote-Filter

Eigene Karte, ab **Pro** — ohne passenden Tarif ist sie gesperrt. Erkennt Emote-Spam — Twitch-Emotes und Unicode-Emojis.

| Einstellung | Standard |
|------------|---------|
| Max. Emotes pro Nachricht | 10 |
| Aktion | 30s |
| Ausnahme ab | VIP |

## Spam-Filter

| Einstellung | Standard |
|------------|---------|
| Max. Nachrichten | 5 |
| Zeitfenster | 10 Sekunden |
| Aktion | 5m |
| Ausnahme ab | VIP |

## Duplikat-Filter

Eigene Karte, ab **Pro** — ohne passenden Tarif ist sie gesperrt. Sie erkennt dieselbe Nachricht, die jemand mehrfach hintereinander schickt.

| Einstellung | Standard |
|------------|---------|
| Max. gleiche Nachrichten | 3 |
| Zeitfenster | 30 Sekunden |

Aktion und Ausnahme übernimmt dieser Filter vom Spam-Filter.

## Zeichen-Wiederholung

Eigene Karte, ab **Pro** — ohne passenden Tarif ist sie gesperrt. Sie erkennt Nachrichten mit vielen gleichen Zeichen hintereinander (z.B. AAAAAAA).

| Einstellung | Standard |
|------------|---------|
| Max. Zeichen-Wiederholungen | 15 |

Aktion und Ausnahme übernimmt dieser Filter vom Spam-Filter.

## Symbol-Filter

Eigene Karte, ab **Pro** — ohne passenden Tarif ist sie gesperrt. Sie erkennt Nachrichten, die zum großen Teil aus Sonderzeichen bestehen.

| Einstellung | Standard |
|------------|---------|
| Max. Sonderzeichen | 50 % |
| Min. Nachrichtenlänge | 5 |

## Link-Filter

| Einstellung | Standard |
|------------|---------|
| Aktion | 5m |
| Ausnahme ab | VIP |
| Whitelist | youtube.com, twitch.tv, clips.twitch.tv |
| !permit Dauer | 60 Sekunden |

### Whitelist

Domains werden als Tags angezeigt. Klicke **+ Domain** um neue hinzuzufügen (mehrere pro Zeile). Standard-Domains: youtube.com, twitch.tv, clips.twitch.tv.

### !permit

Mods können mit `!permit @username` einem User temporär Links erlauben:

```
Mod:     !permit @viewer42
Bot:     @viewer42 darf jetzt für 1 Minute Links posten.
```

!!! note "!permit einschalten"
    `!permit` ist ein Standard-Befehl. Wenn du den Link-Filter nutzt, schalte ihn unter **Commands** → **Default Commands** ein — bei neuen Konten ist er aus.

!!! warning "Twitch AutoMod Konflikt"
    Twitch hat einen eigenen Link-Filter. Wenn dieser aktiv ist, funktioniert `!permit` nur für Botlys Filter — Twitch blockiert trotzdem. Wir empfehlen Twitchs Link-Filter zu deaktivieren und stattdessen Botlys Filter mit Whitelist und !permit zu nutzen.

## Gesperrte Begriffe

Unter den Filtern — volle Breite. Begriffe als rote Tags, Zähler-Badge, **+ Hinzufügen** öffnet Modal (mehrere pro Zeile).

!!! tip "Beste Praxis"
    Starte mit den Standard-Einstellungen und passe sie an deinen Chat an. Ein kleiner Chat braucht weniger aggressive Filter als ein großer.
