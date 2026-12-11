---
title: AutoMod (YouTube)
description: Automatische Chat-Moderation für YouTube-Livestreams.
---

# AutoMod (YouTube)

Schütze deinen YouTube-Chat mit den gleichen Filtern die du von Twitch kennst.

!!! tip "Schritt-für-Schritt-Anleitung"
    [AutoMod für Twitch und YouTube einrichten](../../beispiele/automod-einrichten.md)

## Verfügbare Filter

YouTube AutoMod nutzt die gleichen Filter wie Twitch:

- **Spam-Filter** — Zu viele Nachrichten in kurzer Zeit
- **Link-Filter** — URLs ohne Whitelist
- **Caps-Filter** — Zu viele Großbuchstaben
- **Duplikat-Filter** (Pro/Premium) — Dieselbe Nachricht mehrfach hintereinander, eigene Karte
- **Zeichen-Wiederholung** (Pro/Premium) — Zu viele gleiche Zeichen hintereinander, eigene Karte
- **Geblockte Begriffe** — Wortliste

## Voreinstellungen

Mit **Locker**, **Standard** und **Streng** oben im Bereich füllst du die Felder aller Filter auf einmal, genau wie bei [AutoMod (Twitch)](../twitch/automod.md#voreinstellungen). Gültig wird die Wahl erst mit **Speichern**; Filter, die dein Tarif nicht freischaltet, bleiben unverändert.

## Unterschiede zu Twitch

| Feature | Twitch | YouTube |
|---------|--------|---------|
| Timeout | Ja (X Sekunden) | Nur Nachricht löschen |
| Whisper/DM | Ja | Nein |
| Emote-Erkennung | Twitch Emotes + Emoji | Nur Emoji |
| !permit | Ja | Nein |

!!! warning "Kein Timeout auf YouTube"
    YouTube Live Chat hat keine Timeout-Funktion. Alle Timeout-Aktionen werden zu "Nachricht löschen" umgewandelt.

## Einrichtung

Die YouTube AutoMod-Einstellungen werden separat von Twitch gespeichert. Du kannst für jede Plattform eigene Filter-Schwellwerte setzen.

1. Wähle **YouTube Bot** → **AutoMod**
2. Konfiguriere die Filter wie gewünscht
3. Klicke auf **Speichern**
