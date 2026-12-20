---
title: Geplante Nachrichten
description: Nachrichten, die Botly zu einer festen Zeit oder in einem festen Abstand in einen Discord-Kanal sendet.
---

# Geplante Nachrichten

Mit geplanten Nachrichten sendet Botly einen Text zu einer festen Zeit in einen Kanal deines Discord-Servers: **einmalig** (z. B. eine Erinnerung an ein Event) oder **wiederkehrend** in einem festen Abstand (z. B. jeden Tag um 18:00 Uhr die Regeln oder jede Stunde ein Hinweis auf deinen Stream).

## Einrichtung

1. Gehe zu **Discord** → Server → **Geplante Nachrichten**
2. Klicke auf **+ Nachricht planen**
3. Wähle den **Kanal**, in den Botly die Nachricht senden soll
4. Schreibe den **Text** (höchstens 2000 Zeichen, der Zähler unter dem Feld zeigt den Stand)
5. Wähle die **Art**: **Einmalig** oder **Wiederkehrend** (siehe unten)
6. Lass **Aktiv** eingeschaltet, damit Botly die Nachricht sendet
7. Optional: **Erwähnungen erlauben** (siehe [Erwähnungen und @everyone](#erwahnungen-und-everyone))
8. **Speichern**

In der Liste siehst du je Nachricht den Kanal, den Anfang des Textes, wann sie läuft (z. B. „Täglich“ mit „Nächste: 12.12.2026, 18:00“ oder „Einmalig“ mit „Am 24.12.2026, 18:00“), und den Schalter **Aktiv**. Mit dem Schalter pausierst du eine Nachricht, ohne sie zu löschen. Über die Knöpfe daneben bearbeitest oder löschst du sie.

!!! note "Variablen"
    Variablen wie `{user}` oder `{server}` werden in geplanten Nachrichten nicht ersetzt. `@Rollenname` wird zur Erwähnung der Rolle, `:name:` zum Emoji deines Servers.

## Einmalig oder wiederkehrend

| Art | Felder | Was passiert |
|---|---|---|
| **Einmalig** | Datum und Uhrzeit | Botly sendet die Nachricht genau einmal und schaltet sie danach aus. Der Termin muss mindestens 1 Minute und höchstens 365 Tage in der Zukunft liegen. |
| **Wiederkehrend** | Erste Sendung, Abstand und Einheit | Botly sendet zur ersten Sendung und danach immer im gewählten Abstand. |

Für den Abstand wählst du eine Zahl und die Einheit **Minuten**, **Stunden**, **Tage** oder **Wochen**. Der Abstand muss **mindestens 10 Minuten** und darf **höchstens 30 Tage** betragen.

Liegt die erste Sendung beim Speichern schon in der Vergangenheit, rechnet Botly von dort im Abstand weiter und sendet zum nächsten Termin, der noch kommt. Eine Nachricht für „täglich 18:00“ kannst du also auch mit einem vergangenen Datum anlegen.

!!! tip "Gesendete einmalige Nachrichten"
    Eine gesendete einmalige Nachricht bleibt mit „Gesendet: …“ in der Liste. Du kannst sie bearbeiten, einen neuen Termin wählen und wieder einschalten.

## Zeitzone

Datum und Uhrzeit gibst du in der **Zeitzone deines Browsers** ein. Unter den Feldern steht, welche Zone das ist, z. B. „Zeiten in deiner Zeitzone: Europe/Berlin“. Botly speichert die Zone bei jedem Speichern mit. Die Liste zeigt die Termine in der Zeitzone des Browsers, mit dem du gerade das Dashboard öffnest.

!!! info "Anderer Rechner, andere Zone"
    Speicherst du eine Nachricht auf einem Gerät mit einer anderen Zeitzone, gilt danach diese Zone. Prüfe nach dem Speichern den nächsten Termin in der Liste.

## Zeitumstellung

Bei Sommer- und Winterzeit kommt es auf die Einheit des Abstands an:

- **Ganze Tage und Wochen** (auch 24 oder 48 Stunden): Die Uhrzeit bleibt gleich. „Täglich um 18:00“ kommt auch nach der Umstellung um 18:00 Uhr.
- **Andere Abstände in Minuten und Stunden:** Der Abstand bleibt gleich. „Alle 2 Stunden“ läuft ohne Lücke weiter, die Uhrzeiten verschieben sich deshalb um eine Stunde.

Wählst du eine Uhrzeit, die es am gewählten Tag wegen der Umstellung nicht gibt (z. B. 02:30 Uhr in der Nacht der Umstellung auf Sommerzeit), weist der Dialog darauf hin und nennt die Uhrzeit, zu der Botly stattdessen sendet. Gibt es eine Uhrzeit wegen der Umstellung auf Winterzeit zweimal, sendet Botly beim ersten Mal.

## Erwähnungen und @everyone

Der Schalter **Erwähnungen erlauben** ist anfangs aus.

| Schalter | Was passiert |
|---|---|
| **Aus** (Standard) | Botly pingt niemanden. Erwähnungen erscheinen im Text, lösen aber keine Benachrichtigung aus. |
| **An** | Erwähnte Rollen und Nutzer werden gepingt. |

`@everyone` und `@here` pingen zusätzlich nur, wenn beides gilt:

- Unter **Discord** → Server → **Bot-Nickname** ist **Erwähnungen** eingeschaltet (Einstellung für den ganzen Server).
- Botly hat in Discord das Recht **„Alle erwähnen“** (@everyone, @here und alle Rollen erwähnen).

## Grenzen je Tarif

| Tarif | Geplante Nachrichten je Server |
|---|---|
| Free | 3 |
| Pro | 25 |
| Premium | 50 |

- Die Grenze gilt **je Discord-Server**.
- **Gesendete einmalige Nachrichten zählen nicht mit.** Schaltest du eine gesendete einmalige Nachricht wieder ein, zählt sie wieder.
- Der Kopf der Liste zeigt, wie viele du schon nutzt (z. B. „2 von 3“). Ist die Grenze erreicht, nennt Botly den Tarif mit mehr Platz. Neue Nachrichten anlegen oder eine gesendete einmalige wieder einschalten geht dann erst, wenn du eine andere löschst oder upgradest.
- Wechselst du in einen kleineren Tarif, bleiben vorhandene Nachrichten bestehen und laufen weiter. Du kannst sie bearbeiten und ein- oder ausschalten, aber keine neuen anlegen, bis du wieder unter der Grenze bist.

!!! info "Betreiber und Editoren"
    Geplante Nachrichten verwaltet der Betreiber des Servers und jeder [Editor](editoren.md) mit dem Recht **Geplante Nachrichten**. Für Editoren gilt die Grenze aus dem Tarif des Betreibers.

## Fehlerhinweise

Klappt das Senden nicht, steht in der Liste bei der Nachricht ein **Hinweis**. Er verschwindet nach der nächsten erfolgreichen Sendung oder wenn du die Nachricht speicherst.

| Hinweis in der Liste | Bedeutung | Was du tun kannst |
|---|---|---|
| „Den Kanal gibt es nicht mehr oder Botly sieht ihn nicht …“ | Der Kanal wurde gelöscht oder Botly sieht ihn nicht. Die Nachricht ist **ausgeschaltet**. | Nachricht bearbeiten, einen anderen Kanal wählen und wieder einschalten. |
| „Botly darf in … nicht schreiben …“ | Botly fehlen im Kanal die Rechte. | Gib der Botly-Rolle im Kanal die Rechte **„Kanal ansehen“** und **„Nachrichten senden“**. Eine wiederkehrende Nachricht versucht Botly beim nächsten Termin wieder. Eine einmalige plane neu. |
| „Nicht gesendet: Botly war zum Termin nicht erreichbar …“ | Eine einmalige Nachricht konnte zum Termin nicht gesendet werden, z. B. weil Botly länger als 15 Minuten nicht erreichbar oder nicht auf dem Server war. | Bei Bedarf einen neuen Termin wählen und wieder einschalten. |
| „Nicht gesendet: Nach dem Einsetzen von Erwähnungen und Emojis …“ | Aus `@Rollenname` und `:name:` werden beim Senden längere Discord-Codes. Dadurch kam der Text über 2000 Zeichen. | Text kürzen. |
| „Senden ist fehlgeschlagen …“ | Discord hat die Nachricht nicht angenommen oder nicht rechtzeitig geantwortet. | Wiederkehrende Nachrichten versucht Botly beim nächsten Termin wieder. Ist die Nachricht ausgeschaltet, Kanal und Text prüfen und wieder einschalten. |

## Wenn Botly offline war

Botly prüft alle 30 Sekunden, welche Nachrichten fällig sind. Jede Nachricht wird zu einem Termin höchstens **einmal** gesendet, auch wenn Botly neu startet.

War Botly zum Termin nicht erreichbar, zum Beispiel bei einem Update:

- **Bis 15 Minuten** nach dem Termin holt Botly die Nachricht nach.
- **Später** sendet Botly sie nicht mehr. Eine wiederkehrende Nachricht läuft zum nächsten Termin normal weiter. Eine einmalige bleibt ausgeschaltet und zeigt den Hinweis „Nicht gesendet: Botly war zum Termin nicht erreichbar …“.

Gehört der Server zu keinem Botly-Konto mehr oder ist Botly nicht mehr auf dem Server, sendet Botly nichts.
