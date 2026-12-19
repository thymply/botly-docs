---
title: Auto-Wipe
description: Discord-Kanäle automatisch leeren, je Kanal mit Abstand, Uhrzeit und optionaler Nachricht danach.
---

# Auto-Wipe

Der Auto-Wipe leert einen Discord-Kanal in einem festen Abstand, zum Beispiel jede Nacht um 04:00 Uhr. Jeder Kanal hat seinen eigenen Plan. Auf Wunsch schreibt Botly danach eine Nachricht in den Kanal.

!!! warning "Gelöschte Nachrichten sind weg"
    Botly löscht zum Termin **alle** Nachrichten, die dann im Kanal stehen, auch eigene wie Rollen- und Ticket-Nachrichten. Sie lassen sich nicht wiederherstellen. **Angepinnte Nachrichten bleiben.**

## Einrichtung

1. Gehe zu **Discord** → Server → **AutoMod** → **Wipe** und öffne **Automatischer Wipe**
2. Klicke auf **+ Auto-Wipe anlegen**
3. Wähle den **Kanal**. Je Kanal gibt es höchstens einen Auto-Wipe
4. Lege den Abstand unter **Alle X Tage** (1 bis 365) und die **Uhrzeit** fest
5. Optional: **Nachricht nach dem Wipe** (höchstens 2000 Zeichen). Sie pingt niemanden, und der nächste Wipe löscht sie wieder
6. Lass **Aktiv** eingeschaltet und klicke auf **Speichern**
7. Prüfe im Dialog Kanal und Plan, wähle den **ersten Wipe** und klicke auf **Einschalten**

Mit dem Schalter **Aktiv** in der Liste pausierst du einen Auto-Wipe, ohne ihn zu löschen.

## Erster Termin

Vor dem Einschalten fragt Botly immer nach. Zur Auswahl stehen:

- der **nächste Termin** mit mindestens einer Stunde Vorlauf
- der **erste Termin nach 24 Stunden**

Vorgewählt ist der spätere. Änderst du bei einem laufenden Auto-Wipe nur Abstand oder Uhrzeit, ist der nächste vorgewählt. Gibt es nur einen passenden Termin, zeigt der Dialog ihn ohne Auswahl.

Es zählt, was zum Termin im Kanal steht. Nachrichten, die bis dahin geschrieben werden, löscht der erste Wipe also mit.

## Was beim Wipe passiert

- Der Wipe startet bis zu 30 Sekunden nach der gewählten Uhrzeit.
- Nachrichten, die während des Wipes geschrieben werden, bleiben stehen.
- Nachrichten, die älter als 14 Tage sind, kann Botly nur einzeln löschen. Ein voller Kanal braucht deshalb beim ersten Mal länger.
- Im Audit-Log steht ein Eintrag je Wipe mit Kanal und Anzahl, nicht einer je Nachricht.

Die Uhrzeit gilt in der **Zeitzone deines Browsers** beim Anlegen und bleibt auch bei der Umstellung auf Sommer- oder Winterzeit gleich.

## Rechte

Botly braucht im Kanal **Kanal ansehen**, **Nachrichten verwalten** und **Nachrichtenverlauf anzeigen**, für die Nachricht danach auch **Nachrichten senden**. Fehlt ein Recht zum Löschen, fällt der Termin aus, und der Grund steht beim Eintrag in der Liste.

War Botly zum Termin länger als 15 Minuten nicht erreichbar, wird der Wipe nicht nachgeholt. Der nächste Termin gilt wieder.

## Grenzen je Tarif

| Tarif | Auto-Wipes je Server |
|---|---|
| Free | 1 |
| Pro | 5 |
| Premium | 10 |

!!! info "Nur für Betreiber"
    Auto-Wipes verwaltet nur der Betreiber des Servers in Botly. Editoren sehen den Bereich nicht.
