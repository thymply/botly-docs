---
title: Geburtstage
description: Mitglieder tragen ihren Geburtstag ein, Botly gratuliert am Tag in einem Kanal deiner Wahl.
---

# Geburtstage

Mitglieder deines Discord-Servers tragen ihren Geburtstag selbst ein. Am Tag gratuliert Botly zur gewählten Uhrzeit in einem Kanal deiner Wahl. Das gibt es in allen Plänen.

## Einrichtung

1. Gehe zu **Discord** → Wähle deinen Server → **Geburtstage**
2. Schalte **Gratulation** ein.
3. Wähle den **Kanal** und die **Uhrzeit**. Darunter steht, in welcher Zeitzone die Uhrzeit gilt.
4. Passe die **Nachricht** an. Lässt du sie leer, schreibt Botly „Alles Gute zum Geburtstag, {user}!“.
5. Speichern.

Haben mehrere Mitglieder am selben Tag Geburtstag, stehen alle in einer Nachricht.

## Variablen

| Variable | Bedeutung |
|----------|-----------|
| `{user}` | Erwähnung des Mitglieds |
| `{username}` | Name des Mitglieds |
| `{server}` | Name des Servers |
| `{membercount}` | Anzahl der Mitglieder |

## Befehle für Mitglieder

| Befehl | Wirkung |
|--------|---------|
| `/birthday set` | Geburtstag eintragen, nur Tag und Monat |
| `/birthday show` | Eingetragenen Geburtstag ansehen |
| `/birthday remove` | Geburtstag löschen |

Die Antworten sieht nur das Mitglied selbst. Ein Geburtsjahr fragt Botly nicht ab. Verlässt jemand den Server, löscht Botly den Eintrag.

!!! tip "Befehl wird nicht angezeigt?"
    Neue Befehle erscheinen in Discord manchmal erst nach einem Neuladen. Am PC hilft Strg+R, am Handy die App ganz schließen und neu öffnen.

## Editoren

Mit dem Recht **Geburtstage** können auch [Editoren](editoren.md) den Bereich bearbeiten.
