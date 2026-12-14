---
title: Befehle
description: Eigene Befehle wie !regeln in deinem Discord-Server, Antwort nur in den Kanälen, die du freigibst.
---

# Befehle

Mit **Befehle** legst du eigene Befehle für deinen Discord-Server an, z. B. `!regeln` oder `!discord`. Schreibt jemand den Befehl in einen freigegebenen Kanal, antwortet Botly mit deinem Text. Die Liste gehört zum Server und ist getrennt von deinen Twitch- und YouTube-Befehlen.

!!! info "Alle Pläne"
    Befehle im Discord gibt es in jedem Plan, auch in **Free**, ohne Grenze bei der Anzahl.

## Einrichtung

1. Gehe zu **Discord** → Server → **Befehle**
2. Schalte in der Karte **Einstellungen** den Schalter **Befehle in diesem Server** ein. Er speichert sofort.
3. Wähle unter **Kanäle für Befehle** mit **Hinzufügen** die Kanäle, in denen Botly antworten soll (höchstens 25), und klicke auf **Speichern**.
4. Klicke auf **+ Befehl**, fülle die Felder aus und klicke auf **Speichern**.

!!! warning "Ohne Kanal keine Antwort"
    Botly antwortet nur in den gewählten Kanälen. Ohne Kanal antwortet Botly nirgends. Threads zählen nicht.

## Felder eines Befehls

| Feld | Beschreibung |
|------|-------------|
| **Name** | Mit `!`, `?` oder `$` am Anfang, danach 1 bis 31 Zeichen ohne Leerzeichen und Komma |
| **Aliase** | Weitere Namen für denselben Befehl, mit Komma getrennt, höchstens 10 |
| **Antwort** | Text, den Botly sendet, höchstens 2000 Zeichen |
| **Antwortart** | **Nachricht im Kanal** oder **Antwort auf die Nachricht** |
| **Cooldown (Sekunden)** | Wartezeit, bis der Befehl auf diesem Server wieder antwortet, bis 3600 Sekunden |
| **Rollen** | Wer den Befehl nutzen darf. Leer: alle dürfen. Inhaber und Administratoren dürfen immer. |
| **Aktiv** | Aus = der Befehl ist pausiert |

In der Liste schaltest du einen Befehl mit **Aktiv** ein oder aus, über die Knöpfe daneben bearbeitest oder löschst du ihn.

!!! note "Kein Ping"
    Botly pingt mit Befehlen nie jemanden, auch nicht bei @everyone oder Rollen.

## Aus Twitch/YouTube kopieren

Mit **Aus Twitch/YouTube kopieren** übernimmst du Befehle aus deiner eigenen Twitch- und YouTube-Liste einmalig auf den Server. Danach sind beide Listen unabhängig, Änderungen gleichen sich nicht ab.

- Bedingungen wie „nur live“, „nur offline“ oder ein Ablaufdatum gelten im Discord nicht und fallen weg.
- Antwortarten, die es im Discord nicht gibt, werden zu **Nachricht im Kanal**.
- War ein Befehl auf Twitch oder YouTube nicht für alle, kommt er ausgeschaltet an. Wähle Rollen, bevor du ihn einschaltest. Schaltest du ihn ohne Rollen ein, fragt Botly nach.
- Kopierte Befehle gehören danach zum Server. Andere Betreiber und Editoren mit dem Recht **Befehle** sehen und ändern sie.

## Variablen

In der Antwort gehen die [Command-Variablen](../../referenz/variablen.md), zum Beispiel `{user}` oder `{count}`. Im Discord gilt dabei:

| Variable | Im Discord |
|----------|-----------|
| `{user}` | Anzeigename der Person, die den Befehl geschrieben hat |
| `{channel}` | Name des Textkanals |
| `{count}` | Zähler je Befehl auf diesem Server |
| Stream-Variablen wie `{uptime}`, `{title}`, `{game}`, `{followage}`, `{watchtime}` | Liefern nichts, Botly warnt beim Speichern |
| Pro-Variablen wie `{weather}`, `{steam}`, `{urlfetch}` | Liefern nur etwas, wenn ein Betreiber des Servers Pro oder Premium hat |

## Editoren

Discord-Editoren mit dem Recht **Befehle** verwalten die Befehle dieses Servers. Kopieren aus Twitch/YouTube können nur Betreiber.
