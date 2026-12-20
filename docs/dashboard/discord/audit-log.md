---
title: Audit-Log
description: Server-Ereignisse wie Banns, gelöschte Nachrichten und Rollenänderungen automatisch in einem Discord-Kanal protokollieren.
---

# Audit-Log

Das Audit-Log schreibt in einen Discord-Kanal, was auf deinem Server passiert, zum Beispiel Banns, gelöschte Nachrichten oder neue Rollen. Du wählst aus, welche Ereignisse dort erscheinen.

!!! info "In allen Plänen"
    Das Audit-Log gibt es in jedem Plan ohne Limit. Einstellen kann es nur der Betreiber des Servers, Editoren sehen den Bereich nicht.

## Einrichtung

1. Lege in Discord einen Kanal für das Protokoll an, den nur dein Team sehen kann
2. Gehe zu **Discord** → Server → **Audit-Log**
3. Schalte **Audit-Log aktivieren** ein
4. Wähle den **Log-Kanal**
5. Schalte unter **Ereignisse** ein, was du protokollieren willst. Am Anfang ist alles aus
6. Klicke auf **Speichern**

!!! warning "Log-Kanal nicht öffentlich machen"
    Im Log-Kanal stehen auch Texte von gelöschten und bearbeiteten Nachrichten. Gib nur deinem Team Zugriff.

## Ereignisse

Mit dem Schalter einer Gruppe schaltest du alle ihre Ereignisse auf einmal.

| Gruppe | Ereignisse |
|--------|-----------|
| **Moderation** | Benutzer gebannt, entbannt, gekickt, in Timeout, Timeout aufgehoben |
| **Nachrichten** | Nachricht gelöscht, Nachricht bearbeitet, mehrere Nachrichten gelöscht |
| **Mitglieder** | Mitglied beigetreten, Mitglied verlassen, Nickname geändert, Rollen geändert |
| **Kanäle** | Kanal erstellt, gelöscht, aktualisiert |
| **Rollen** | Rolle erstellt, gelöscht, aktualisiert |
| **Server** | Server, Emoji oder Sticker aktualisiert |
| **Voice** | Voice-Kanal beigetreten, verlassen, gewechselt |

!!! tip "Klein anfangen"
    Beginne mit **Moderation** und **Nachrichten**. Beitritte und Voice-Wechsel erzeugen auf großen Servern sehr viele Einträge.

## Rechte

| Recht der Botly-Rolle | Wofür |
|---|---|
| **Kanal ansehen**, **Nachrichten senden**, **Links einbetten** im Log-Kanal | Damit Botly die Einträge schreiben kann |
| **Kanal ansehen** in den übrigen Kanälen | Botly protokolliert Nachrichten nur aus Kanälen, die es sieht |
| **Audit-Log anzeigen** | Damit Botly Kicks erkennt und bei Kicks und Banns Moderator und Grund nennen kann |

!!! note "Audit-Log anzeigen von Hand geben"
    Das Recht **Audit-Log anzeigen** gehört nicht zur Einladung von Botly. Gib es der Botly-Rolle in Discord unter **Servereinstellungen** → **Rollen**. Ohne dieses Recht erscheint ein Kick als „Mitglied verlassen“.

## Gut zu wissen

- **Text gelöschter Nachrichten:** Botly zeigt ihn nur, wenn es die Nachricht noch im Zwischenspeicher hat. Bei älteren Nachrichten steht nur die Nachrichten-ID im Eintrag.
- **Mehrere Nachrichten auf einmal:** Dafür gibt es einen Eintrag mit Kanal und Anzahl, ohne die Texte. Das gilt auch für den [Auto-Wipe](auto-wipe.md).
- **Bearbeitete Nachrichten von Bots** werden in der Regel nicht protokolliert.
- **Temporäre Voice-Kanäle** aus [Temp-Voice](temp-voice.md): Beitritt, Verlassen und Wechsel stehen nur im Protokoll, wenn du in der Gruppe **Voice** auch **Temporäre Voice-Kanäle einbeziehen** einschaltest. Anfangs ist das aus, und der Schalter der Gruppe ändert es nicht mit. Dass ein temporärer Kanal gelöscht wird, protokolliert Botly nicht.
- **Sprache:** Die Einträge im Log-Kanal sind auf Deutsch.

## Häufige Fragen

??? question "Im Log-Kanal kommt nichts an"
    Prüfe der Reihe nach:

    1. Ist **Audit-Log aktivieren** eingeschaltet und gespeichert?
    2. Ist ein **Log-Kanal** gewählt, und gibt es ihn noch?
    3. Ist das Ereignis unter **Ereignisse** eingeschaltet?
    4. Darf die Botly-Rolle im Log-Kanal schreiben und Links einbetten?

??? question "Ist das dasselbe wie das Audit-Log von Discord?"
    Nein. Discord hat ein eigenes Audit-Log in den Servereinstellungen. Botly schreibt deine ausgewählten Ereignisse in einen Kanal, dazu zum Beispiel gelöschte Nachrichten und Voice-Wechsel.
