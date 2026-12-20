---
title: Editoren (YouTube)
description: Andere Nutzer zu deinem YouTube-Bot einladen und festlegen, welche Bereiche sie bearbeiten dürfen.
---

# Editoren (YouTube)

Lade Freunde oder Moderatoren ein, deinen YouTube-Bot mitzuverwalten. Du legst fest, welche Bereiche sie bearbeiten dürfen.

YouTube-Editoren sind von Twitch-Editoren getrennt. Wer deinen Twitch-Bot bearbeitet, bekommt dadurch keinen Zugriff auf deinen YouTube-Bot.

## Editor einladen

1. Gehe zu **YouTube Bot** → **Editoren** (Gruppe **Einstellungen**)
2. Klicke auf **Einladungslink erstellen**
3. Schalte die **Rechte** ein, die der Editor bekommen soll. Mindestens eines ist nötig
4. Klicke auf **Link erstellen** und dann auf **Kopieren**
5. Schicke den Link dem Editor, am besten in einer privaten Nachricht

Der Editor öffnet den Link, meldet sich bei Botly an, prüft die Angaben und klickt auf **Annehmen**.

!!! warning "Link nur privat verschicken"
    Der Link gilt 48 Stunden und lässt sich einmal einlösen. Wer ihn zuerst einlöst, wird Editor.

!!! note "Kanal muss verbunden sein"
    Zum Einladen muss dein YouTube-Kanal verbunden sein. Bestehende Editoren kannst du auch ohne verbundenen Kanal bearbeiten und entfernen.

## Rechte

| Recht | Was der Editor bearbeitet |
|-------|---------------------------|
| **Commands** | Befehle und Keywords |
| **Auto-Mod** | AutoMod und [Gelöschte Nachrichten](../twitch/geloeschte-nachrichten.md) |
| **Giveaway** | Giveaways starten, ziehen und beenden |
| **Counter** | Counter und ihre Werte |
| **Mitspieler** | Mitspieler-Liste |
| **Regulars** | Stammzuschauer |

Editoren können **nicht**:

- dein Bot-Konto ändern oder trennen
- andere Editoren einladen oder entfernen
- dein Abonnement verwalten oder deinen Account löschen

## Unterschiede zu Twitch

| | Twitch | YouTube |
|---|---|---|
| Commands, Auto-Mod, Giveaway, Counter, Mitspieler, Regulars | Ja | Ja |
| Countdown, Auto-Clip, Clips Dashboard, Kanalpunkte, Event-Nachrichten | Ja | Nein, gibt es nur auf Twitch |

### Einträge für beide Plattformen

Manche Einträge gelten für Twitch und YouTube zugleich, zum Beispiel ein Command auf „Twitch & YouTube“. Hat ein Editor nur das YouTube-Recht, gilt:

- **Ändern** kann er nur, was allein für YouTube gilt. Für Einträge auf beiden Plattformen braucht er auch das Recht auf Twitch.
- **Benutzen** kann er auch gemeinsame Einträge: einen Counter hoch- oder runterzählen, ein Giveaway schließen, den Gewinner ziehen und aus der Mitspieler-Liste ziehen.

!!! tip "Beide Plattformen"
    Soll jemand alles bearbeiten, lade ihn auf beiden Plattformen ein: einmal unter **Twitch Bot** → **Editoren** und einmal unter **YouTube Bot** → **Editoren**.

## Rechte ändern oder Editor entfernen

In der Liste siehst du alle Editoren mit ihren Rechten. Mit dem Stift (**Rechte bearbeiten**) änderst du die Rechte, mit **Editor entfernen** nimmst du den Zugriff zurück. Botly fragt vorher nach.

Unter **Offene Einladungen** stehen Links, die noch niemand eingelöst hat. Mit **Einladung löschen** machst du einen Link ungültig.

## Häufige Fragen

??? question "Was passiert, wenn ich meinen Kanal trenne?"
    Deine Editoren haben dann keinen Zugriff mehr. Verbindest du denselben Kanal wieder, gelten ihre Rechte wieder. Verbindest du einen anderen Kanal, gelten sie dort nicht.

??? question "Was passiert, wenn ein Editor noch eine Einladung annimmt?"
    Dann gelten die Rechte aus der neuen Einladung, die alten werden ersetzt.

??? question "Mein Editor landet auf der Abo-Seite"
    Der YouTube-Bot lässt sich im Dashboard nur mit Pro oder Premium öffnen. Das gilt zurzeit auch für das eigene Konto des Editors.
