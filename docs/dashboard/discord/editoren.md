---
title: Editoren (Discord)
description: Andere Nutzer zur Verwaltung deines Discord-Servers in Botly einladen und Rechte vergeben.
---

# Editoren (Discord)

Lade Teammitglieder ein, Botly auf deinem Discord-Server mitzuverwalten. Sie brauchen dafür in Discord selbst keine besonderen Rechte.

!!! info "Wer darf einladen?"
    Editoren verwaltest du, wenn du auf dem Server in Discord das Recht **Administrator** oder **Server verwalten** hast und dein Discord-Account mit Botly verbunden ist. Wer diese Rechte hat, braucht selbst keine Einladung.

## Editor einladen

1. Gehe zu **Discord** → Server → **Editoren** (Gruppe **Einstellungen**)
2. Klicke auf **Einladungslink erstellen**
3. Schalte die **Rechte** ein, die der Editor bekommen soll. Mindestens eines ist nötig
4. Klicke auf **Link erstellen** und dann auf **Kopieren**
5. Schicke den Link dem Editor, am besten in einer privaten Nachricht

Der Editor öffnet den Link, meldet sich bei Botly an, prüft die Angaben und klickt auf **Annehmen**.

!!! warning "Link nur privat verschicken"
    Der Link gilt 48 Stunden und lässt sich einmal einlösen. Wer ihn zuerst einlöst, wird Editor. Poste ihn deshalb nicht in einem öffentlichen Kanal.

## Rechte

| Recht | Bereich |
|-------|---------|
| **Welcome** | [Willkommensnachrichten](welcome.md) |
| **Auto-Mod** | [AutoMod](automod.md) |
| **Spielvorschläge** | [Spielvorschläge](duplikate.md) |
| **Temp-Voice** | [Temp-Voice](temp-voice.md) |
| **Reaction Roles** | [Reaction Roles](reaction-roles.md) |
| **Live-Ankündigungen** | [Live-Ankündigungen](live-ankuendigungen.md) |
| **Bot-Nickname** | [Bot-Nickname](bot-nickname.md) |
| **Clips Dashboard** | Clips und Clip-Abstimmungen in Kanäle dieses Servers posten |
| **Commands** | [Befehle](befehle.md) des Servers |
| **Geplante Nachrichten** | [Geplante Nachrichten](geplante-nachrichten.md) |
| **Geburtstage** | [Geburtstage](geburtstage.md) |

Ein Editor sieht in der Seitenleiste nur die Bereiche, für die er ein Recht hat.

### Nur für Betreiber

Diese Bereiche kannst du nicht freigeben:

- [Audit-Log](audit-log.md)
- [Tickets](tickets.md)
- **Editoren**
- [Auto-Wipe](auto-wipe.md)

Auch das Kopieren von Befehlen auf einen anderen Server bleibt dem Betreiber vorbehalten.

## Rechte ändern oder Editor entfernen

In der Liste siehst du alle Editoren mit ihren Rechten. Mit dem Stift (**Rechte bearbeiten**) änderst du die Rechte, mit **Editor entfernen** nimmst du den Zugriff zurück. Botly fragt vorher nach.

Unter **Offene Einladungen** stehen Links, die noch niemand eingelöst hat. Mit **Einladung löschen** machst du einen Link ungültig.

## Häufige Fragen

??? question "Mein Editor sieht keine Bereiche"
    Steht dort „Für diesen Server sind dir keine Bereiche freigegeben.“, fehlen ihm Rechte. Gib sie ihm mit **Rechte bearbeiten**.

??? question "Die Einladung funktioniert nicht"
    Prüfe, ob sie älter als 48 Stunden ist oder schon eingelöst wurde. Wer sie erstellt hat, muss den Server beim Einlösen noch verwalten dürfen. Erstelle im Zweifel einen neuen Link.

??? question "Darf ein Editor auch meinen Twitch- oder YouTube-Bot bearbeiten?"
    Nein. Die Rechte gelten nur für diesen Server. Für [Twitch](../twitch/editoren.md) und [YouTube](../youtube/editoren.md) lädst du ihn getrennt ein.
