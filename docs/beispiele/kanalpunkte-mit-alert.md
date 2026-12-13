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
3. Schalte im Bereich **Allgemein** **Aktiv in dieser Box** ein.
4. Stelle bei Bedarf die **Dauer (Sekunden)** ein.
5. Klicke auf **Speichern**.

### 3. Belohnung anlegen

1. Klicke links auf **Kanalpunkte** und dann auf **+ Neue Belohnung**.
2. Trage den **Titel der Belohnung** ein, z. B. „Hydrieren“, und die **Kosten (Kanalpunkte)**.
3. Optional: Schreibe eine **Beschreibung** für deine Zuschauer.
4. Lass **Overlay-Alert zeigen** eingeschaltet.
5. Optional: Schreibe einen **Eigenen Alert-Text (optional)**, z. B. `{user} hat {reward} eingelöst!`. Leer lassen zeigt den Standard-Alert.
6. Optional: Schalte **Bot antwortet im Chat** ein und trage die **Chat-Antwort** ein.
7. Klicke auf **Speichern**. Botly legt die Belohnung auf Twitch an und meldet „Belohnung angelegt.“. Der Dialog bleibt offen.

### 4. Testen

1. Klicke im Dialog unter **Anzeige im Overlay** auf **Test im Overlay**.
2. Botly meldet „Test an das Overlay gesendet.“ und der Alert erscheint in deiner OBS-Browserquelle.

Du kannst auch im Alert-Editor beim Alert **Kanalpunkte** auf **Test-Alert senden** klicken.

### Variablen für Alert-Text und Chat-Antwort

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
| „Kanalpunkte-Alerts sind aus, der Test wird nicht gezeigt.“ | Schalte den Alert **Kanalpunkte** in einer Alert-Box mit **Aktiv in dieser Box** ein und klicke auf **Speichern**. |
| „Overlay-Alert zeigen“ ist bei dieser Belohnung aus | Schalte **Overlay-Alert zeigen** in der Belohnung ein und speichere. |
| Test gesendet, aber in OBS nichts zu sehen | Die Browserquelle muss in der aktiven Szene sichtbar sein. Prüfe auch, ob in OBS der Link der Alert-Box steht, in der Kanalpunkte aktiv sind. |
| Titel oder Kosten lassen sich nicht ändern („Nicht von Botly“) | Die Belohnung wurde auf Twitch oder mit einem anderen Werkzeug angelegt. Titel und Kosten änderst du dann auf Twitch. Alert und Chat-Antwort stellst du trotzdem in Botly ein. |

## Mehr dazu

- Belohnungen verwalten, Editoren, alle Felder: [Kanalpunkte](../dashboard/twitch/kanalpunkte.md)
- Alert-Boxen, Overlay-Links, OBS und Alert-Gestaltung: [Overlays & Alerts](../dashboard/overlays-alerts.md)
