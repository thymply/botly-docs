---
title: Kanalpunkte
description: Kanalpunkte-Belohnungen im Dashboard anlegen und bearbeiten, die Reaktion je Belohnung im Alert-Editor einrichten.
---

# Kanalpunkte

Im Bereich **Kanalpunkte** verwaltest du die Belohnungen deines Twitch-Kanals direkt im Dashboard. Was beim Einlösen passiert, also Overlay-Alert, Text und Chat-Nachricht, richtest du je Belohnung im Alert-Editor ein.

!!! tip "Schritt-für-Schritt-Anleitung"
    [Kanalpunkte-Belohnung mit Alert im Stream](../../beispiele/kanalpunkte-mit-alert.md)

!!! info "Ab Pro"
    Kanalpunkte sind ab dem **Pro**-Plan verfügbar (auch in **Premium**). Im Free-Plan zeigt der Bereich einen Hinweis mit Link zum Upgrade.

!!! note "Nur für Affiliates und Partner"
    Kanalpunkte gibt es bei Twitch nur für Affiliates und Partner. Ist dein Kanal keins von beiden, zeigt Botly einen Hinweis statt der Liste.

## Belohnungen verwalten

1. Gehe zu **Twitch Bot** → **Kanalpunkte**
2. Klicke auf **+ Neue Belohnung** oder beim gewünschten Eintrag auf das Stift-Symbol
3. Fülle die Felder aus und klicke auf **Speichern**

| Feld | Beschreibung |
|------|-------------|
| **Titel** | Name der Belohnung, höchstens 45 Zeichen |
| **Kosten (Kanalpunkte)** | Preis in Kanalpunkten, mindestens 1 |
| **Beschreibung für Zuschauer** | Erklärung der Belohnung, höchstens 200 Zeichen |
| **Belohnung aktiv** | Aus = die Belohnung ist auf Twitch pausiert |
| **Zuschauer muss einen Text eingeben** | Zuschauer schreiben beim Einlösen einen Text (z. B. einen Songwunsch) |
| **Cooldown aktiv** / **Cooldown (Sekunden)** | Wartezeit, bis die Belohnung wieder eingelöst werden kann, 1 bis 604800 Sekunden |

Mit dem Papierkorb-Symbol löschst du eine Belohnung auf Twitch. Botly fragt vorher nach.

!!! note "VIP auf Zeit"
    Beim Trennen von Twitch endet VIP auf Zeit bei deinen Zuschauern sofort.

### Belohnungen, die nicht mit Botly angelegt wurden

Twitch erlaubt Änderungen nur an Belohnungen, die mit derselben Anwendung angelegt wurden. Belohnungen, die du auf Twitch oder mit einem anderen Werkzeug erstellt hast, tragen den Hinweis **Nicht von Botly**:

- Titel, Kosten, Beschreibung und Löschen änderst du für sie nur auf Twitch.
- Ihre Reaktion richtest du trotzdem im Alert-Editor ein.

## Reaktion je Belohnung im Alert-Editor

Die Belohnung selbst löst keine eigene Aktion mehr aus. Alert, Text, Dauer und Chat-Nachricht einer Belohnung stehen in ihrer **Variante** des Alerts **Kanalpunkte** im Alert-Editor.

1. Öffne die Belohnung mit dem Stift-Symbol.
2. Klicke auf **Reaktion einrichten**. Botly schließt den Dialog und öffnet den Alert **Kanalpunkte** mit der Variante dieser Belohnung. Fehlt sie noch, legt Botly sie an.
3. Stelle die Variante ein und speichere.

Hast du im Dialog etwas geändert, speichere die Belohnung zuerst. Den Knopf siehst du als Inhaber des Kanals ab Pro.

| Plan | Was du je Belohnung einstellst |
|------|-------------------------------|
| **Pro** | In der Karte **Belohnungen**: **Nachricht**, ob der Alert im Overlay erscheint, Dauer, Chat-Nachricht und die **Antworten bei VIP auf Zeit**. Die Gestaltung kommt von den übrigen Belohnungen. |
| **Premium** | Zusätzlich die **Darstellung**: **Eigene Gestaltung** (Schrift, Farben, Bild, Ton wie bei jeder Variante) oder **Wie die übrigen Belohnungen** (Gestaltung vom Alert **Kanalpunkte**, Text, Dauer und Chat-Nachricht aus der Variante). |

Der Alert **Kanalpunkte** hat bis zu 61 Varianten. Mehr zu Varianten und Gestaltung: [Overlays & Alerts](../overlays-alerts.md).

!!! warning "Kanalpunkte in einer Alert-Box aktiv"
    Ein Kanalpunkte-Alert erscheint nur im Overlay, wenn der Alert **Kanalpunkte** auf **Overlay und Chat** steht und in einer Alert-Box aktiv ist (**Twitch Bot** → **Alerts**, Box öffnen).

In der Spalte **Variante** der Liste siehst du je Belohnung **Variante an**, **Variante aus** oder **Keine Variante**. Belohnungen ohne eigene Variante: Mit Premium gilt für sie die Variante für **Alle Belohnungen**. Ist keine davon eingeschaltet, zeigt der Alert bei ihnen nichts an und sendet keine Chat-Nachricht. Mit Pro erscheint der Alert **Kanalpunkte** wie gewohnt. Die Antwort bei VIP auf Zeit kommt in beiden Fällen.

### Testen

Mit **Test im Overlay** im Dialog schickst du einen Test mit Titel und Kosten der gespeicherten Belohnung an dein Overlay. Blendet die Variante den Alert aus oder passt mit Premium keine eingeschaltete Variante, meldet Botly, dass der Test nicht gezeigt wird.

### Variablen

In Nachricht und Chat-Nachricht der Variante gehen `{user}`, `{reward}`, `{cost}` und `{input}` (Text, den die Person beim Einlösen eingegeben hat).

## Editoren

Editoren mit dem Recht **Kanalpunkte** sehen und bearbeiten diesen Bereich für deinen Kanal. Ohne das Recht zeigt Botly ihnen einen Hinweis. Rechte vergibst du unter [Editoren](editoren.md).
