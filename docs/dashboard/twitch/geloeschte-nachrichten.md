---
title: Gelöschte Nachrichten
description: Sieh nach, welche Nachrichten Botlys AutoMod in den letzten 7 Tagen gelöscht hat und warum.
---

# Gelöschte Nachrichten

Hier siehst du, welche Chat-Nachrichten Botlys AutoMod gelöscht hat und welcher Filter der Grund war. So prüfst du schnell, ob ein Filter zu streng ist.

Du findest den Bereich unter **Twitch Bot** → **Gelöschte Nachrichten** und unter **YouTube Bot** → **Gelöschte Nachrichten**.

!!! info "In allen Plänen"
    Der Bereich ist in jedem Plan gleich. Der YouTube-Bot selbst braucht Pro oder Premium.

## Was du siehst

| Spalte | Bedeutung |
|--------|-----------|
| **Zeitpunkt** | Wann die Nachricht gelöscht wurde |
| **Plattform** | Twitch oder YouTube |
| **Username** | Wer sie geschrieben hat |
| **Nachricht** | Der Text der Nachricht, höchstens 24 Stunden lang. Danach steht dort **Text nicht mehr gespeichert** |
| **Grund** | Der Filter, der ausgelöst hat, z. B. **Link-Filter** oder **Caps-Filter** |

Die neuesten Einträge stehen oben.

## Suchen und filtern

- **Suche** — nach Username oder Text der Nachricht. Nach dem Text findest du nur Nachrichten, deren Text noch gespeichert ist
- **Plattform** — Alle Plattformen, Twitch oder YouTube. Auf der YouTube-Seite siehst du nur YouTube, die Auswahl entfällt dort
- **Zeitraum** — Heute, Letzte 24h oder Letzte 7 Tage

Je Seite stehen 50 Einträge. Auswählen kannst du die ersten 10 Seiten. Suchst du etwas Älteres, grenze die Liste mit der Suche ein.

## Was Botly speichert

- **Nur gelöschte Nachrichten:** Botly speichert eine Nachricht nur, wenn AutoMod sie gelöscht hat. Alle anderen Nachrichten speichert Botly hier nicht.
- **Gespeichert werden** Username, Anzeigename, Text, Zeitpunkt, Plattform, Kanal und der Grund.
- **Text höchstens 24 Stunden, der Rest 7 Tage:** Den Text löscht Botly nach höchstens 24 Stunden, Username, Zeitpunkt und Grund nach 7 Tagen. Das geschieht automatisch.

!!! note "Löschungen durch Moderatoren"
    Löschst du oder ein Mod eine Nachricht von Hand, erscheint sie hier nicht. Auch was Twitchs eigener AutoMod zurückhält, steht nicht in der Liste.

## Wer die Liste sieht

- **Du** als Inhaber des Kanals
- **Editoren** mit dem Recht **Auto-Mod** für die jeweilige Plattform (siehe [Editoren](editoren.md))

Deine Zuschauer sehen die Liste nicht.

## Häufige Fragen

??? question "Die Liste ist leer, ist das ein Fehler?"
    Nein. Hier steht nur etwas, wenn AutoMod in diesem Zeitraum eine Nachricht gelöscht hat. Prüfe unter **AutoMod**, ob AutoMod und die gewünschten Filter eingeschaltet sind.

??? question "Ein Filter löscht zu viel, was kann ich tun?"
    Sieh in der Spalte **Grund** nach, welcher Filter es war. Stelle ihn dann unter **AutoMod** lockerer ein oder nimm Gruppen mit **Ausnahme ab** aus. Mehr dazu: [AutoMod (Twitch)](automod.md) und [AutoMod (YouTube)](../youtube/automod.md).

??? question "Kann ich eine gelöschte Nachricht wiederherstellen?"
    Nein. Die Liste zeigt dir nur den Text, und den höchstens 24 Stunden lang.
