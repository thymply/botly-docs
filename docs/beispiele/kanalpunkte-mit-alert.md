---
title: Kanalpunkte-Belohnung mit Alert im Stream
description: Schritt für Schritt eine Twitch-Kanalpunkte-Belohnung anlegen, die beim Einlösen einen Alert in OBS zeigt.
---

# Kanalpunkte-Belohnung mit Alert im Stream

**Ziel:** Löst ein Zuschauer eine Kanalpunkte-Belohnung ein, erscheint in deinem Stream ein Alert mit seinem Namen.

## Voraussetzungen

- Ein Botly-Konto mit **Pro** oder **Premium**. Kanalpunkte und Overlays sind im Free-Plan gesperrt.
- Dein Twitch-Kanal ist Affiliate oder Partner. Nur dann gibt es bei Twitch Kanalpunkte.
- Dein Twitch-Kanal ist mit Botly verbunden ([Erster Bot](../erste-schritte/erster-bot.md)).
- OBS oder ein anderes Streaming-Programm mit Browserquelle.

## Schritt für Schritt

### 1. Alert-Box anlegen

1. Öffne **Twitch Bot** und klicke links auf **Alerts**.
2. Klicke auf **Neue Alert-Box**.
3. Trage unter **Name der Alert-Box** einen Namen ein, z. B. „Hauptszene“, und wähle die **Leinwand**, also die Größe deiner Szene, z. B. 1920 × 1080.
4. Klicke auf **Anlegen**. Botly legt die Box mit ihrem Overlay-Link an.
5. Klicke bei der Box auf **Öffnen** und oben links in der Karte **Overlay-Link dieser Box** auf **Link kopieren**.
6. Füge in OBS eine Quelle vom Typ **Browser** hinzu. Trage den Link als URL ein, dazu dieselbe Breite und Höhe wie die Leinwand.

Hast du schon eine Alert-Box in OBS, überspringe diesen Schritt.

### 2. Kanalpunkte-Alerts einschalten

1. Öffne unter **Alerts** die Alert-Box mit **Öffnen**.
2. Wähle links in der Gruppe **Twitch** den Alert **Kanalpunkte**.
3. Wähle im Bereich **Allgemein** unter **Was soll passieren?** den Eintrag **Overlay und Chat** und prüfe, dass **Aktiv in dieser Box** eingeschaltet ist.
4. Stelle bei Bedarf die **Dauer (Sekunden)** ein.
5. Klicke auf **Speichern**.

### 3. Belohnung anlegen

1. Klicke links auf **Kanalpunkte** und dann auf **+ Neue Belohnung**.
2. Trage den **Titel der Belohnung** ein, z. B. „Hydrieren“, und die **Kosten (Kanalpunkte)**.
3. Optional: Schreibe eine **Beschreibung** für deine Zuschauer.
4. Klicke auf **Speichern**. Botly legt die Belohnung auf Twitch an und meldet „Belohnung angelegt.“. Der Dialog bleibt offen.

Ohne weitere Einstellung zeigt die Belohnung beim Einlösen den Alert **Kanalpunkte** aus Schritt 2.

### 4. Reaktion einrichten (optional)

Eigener Text, eigene Chat-Nachricht oder eine eigene Gestaltung für diese Belohnung stehen in ihrer Variante im Alert-Editor.

1. Klicke im Dialog der Belohnung auf **Reaktion einrichten**. Botly öffnet den Alert **Kanalpunkte** mit der Variante dieser Belohnung.
2. Trage eine **Nachricht** ein, z. B. `{user} hat {reward} eingelöst!`, und bei Bedarf eine Chat-Nachricht.
3. Mit Premium wählst du außerdem die **Darstellung**: **Eigene Gestaltung** oder **Wie die übrigen Belohnungen**.
4. Klicke auf **Speichern**.

### 5. Testen

1. Öffne die Belohnung mit dem Stift-Symbol und klicke auf **Test im Overlay**.
2. Botly meldet „Test an das Overlay gesendet.“ und der Alert erscheint in deiner OBS-Browserquelle.

Du kannst auch im Alert-Editor beim Alert **Kanalpunkte** auf **Test-Alert senden** klicken.

### Variablen für Nachricht und Chat-Nachricht

| Variable | Inhalt |
|----------|--------|
| `{user}` | Name der Person, die eingelöst hat |
| `{reward}` | Titel der Belohnung |
| `{cost}` | Kosten in Kanalpunkten |
| `{input}` | Text, den die Person beim Einlösen eingegeben hat |

## Häufige Fehler

| Problem | Lösung |
|---------|--------|
| „Kanalpunkte gibt es ab Pro.“ | Der Bereich braucht Pro oder Premium. |
| „Kanalpunkte gibt es nur für Twitch-Affiliates und -Partner.“ | Twitch vergibt Kanalpunkte erst ab Affiliate. Botly kann das nicht umgehen. |
| „Botly fehlt die Twitch-Berechtigung für Kanalpunkte.“ | Verbinde deinen Twitch-Kanal neu und bestätige dabei alle Rechte. |
| „Du hast noch keine Alert-Box.“ | Lege zuerst wie in Schritt 1 unter **Alerts** eine Alert-Box an und füge ihren Link in OBS ein. |
| „Kanalpunkte-Alerts sind aus, der Test wird nicht gezeigt.“ | Stelle den Alert **Kanalpunkte** in einer Alert-Box auf **Overlay und Chat**, prüfe **Aktiv in dieser Box** und klicke auf **Speichern**. |
| „Die Variante dieser Belohnung blendet den Alert im Overlay aus. Der Test wird nicht gezeigt.“ | Öffne mit **Reaktion einrichten** die Variante und schalte das Ausblenden im Overlay aus. |
| Test gesendet, aber in OBS nichts zu sehen | Die Browserquelle muss in der aktiven Szene sichtbar sein. Prüfe auch, ob in OBS der Link der Alert-Box steht, in der Kanalpunkte aktiv sind. |
| Titel oder Kosten lassen sich nicht ändern („Nicht von Botly“) | Die Belohnung wurde auf Twitch oder mit einem anderen Werkzeug angelegt. Titel und Kosten änderst du dann auf Twitch. Die Reaktion richtest du trotzdem im Alert-Editor ein. |

## Mehr dazu

- Belohnungen verwalten, Reaktion je Belohnung, Editoren: [Kanalpunkte](../dashboard/twitch/kanalpunkte.md)
- Alert-Boxen, Overlay-Links, OBS und Alert-Gestaltung: [Overlays & Alerts](../dashboard/overlays-alerts.md)
