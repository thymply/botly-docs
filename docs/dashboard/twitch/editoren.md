---
title: Editoren
description: Andere Nutzer zur Bot-Verwaltung einladen und Rechte vergeben.
---

# Editoren

Lade Freunde oder Moderatoren ein deinen Bot mitzuverwalten — mit eigenen Zugangsdaten und Rechten.

## Editor einladen

1. Gehe zu **Twitch Bot** → **Editoren**
2. Klicke auf **Einladungslink erstellen**
3. Wähle die Rechte, mindestens eines ist nötig
4. Klicke auf **Link erstellen** und schicke den Link dem Editor

Der Editor öffnet den Link, meldet sich mit seinem eigenen Account bei Botly an und klickt auf **Annehmen**. Danach kann er die freigegebenen Bereiche deines Bots verwalten.

!!! warning "Link nur privat verschicken"
    Der Link gilt 48 Stunden und lässt sich einmal einlösen. Wer ihn zuerst einlöst, wird Editor.

<!-- Screenshot: Editoren verwalten -->

## Was kann ein Editor?

Du vergibst jedes Recht einzeln:

| Recht | Was der Editor bearbeitet |
|-------|---------------------------|
| **Commands** | [Commands](commands.md) |
| **Auto-Mod** | [AutoMod](automod.md) und [Gelöschte Nachrichten](geloeschte-nachrichten.md) |
| **Giveaway** | [Giveaways](giveaway.md) |
| **Counter** | [Counter](counter.md) |
| **Countdown** | [Countdowns](countdown.md) |
| **Mitspieler** | [Mitspieler-Liste](mitspieler.md) |
| **Regulars** | [Regulars](regulars.md) |
| **Auto-Clip** | [Auto-Clip](auto-clip.md) |
| **Clips Dashboard** | [Clips Dashboard](clips-dashboard.md) |
| **Kanalpunkte** | [Kanalpunkte-Belohnungen](kanalpunkte.md) |
| **Event-Nachrichten** | Chat-Nachrichten der [Alerts](../overlays-alerts.md), nicht das Overlay und die Gestaltung |

Editoren können **nicht**:

- Das Bot-Konto ändern oder entfernen
- Andere Editoren einladen oder entfernen
- Das Abonnement verwalten
- Den Account löschen

## Editor vs. Twitch-Moderator

| | Botly-Editor | Twitch-Mod |
|---|---|---|
| Dashboard-Zugang | Ja | Nein |
| Commands verwalten | Ja | Nein |
| Chat moderieren | Nein | Ja |
| AutoMod konfigurieren | Ja | Nein |
| Im Chat timeout/ban | Nein | Ja |

!!! tip "Kombination"
    Mache deine Twitch-Mods zu Botly-Editoren — so können sie Commands direkt im Dashboard anpassen ohne dich fragen zu müssen.

## Editor entfernen

Klicke auf das Löschen-Symbol neben dem Editor-Namen. Der Zugang wird sofort entzogen.

## Einladungscode (Alternative)

Den Code aus dem Einladungslink löst der Editor auch unter **Allgemein** → **Einladungscode** ein.

!!! info "Free-Plan: max. 1 Editor"
    Im Free-Plan kannst du maximal einen Editor hinzufügen. Ab Pro gibt es kein Limit.
