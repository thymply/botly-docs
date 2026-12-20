---
title: Einstellungen
description: Sprache, KI-Einstellungen und weitere Optionen im Dashboard.
---

# Einstellungen

Passe Botly an deine Bedürfnisse an — Sprache, KI und Account-Verwaltung.

## Sprache (DE/EN)

Botly ist auf Deutsch und Englisch verfügbar. Zum Umschalten klicke auf **DE** oder **EN** im Header.

Die Sprache wird als Cookie gespeichert und bleibt beim nächsten Besuch erhalten. Sie gilt für das gesamte Dashboard.

## KI-Einstellungen

Unter **Twitch Bot** → **KI-Einstellungen** richtest du automatische KI-Antworten im Twitch-Chat ein:

- **Provider** — OpenAI oder Anthropic
- **Modell** — GPT-4o Mini oder GPT-4o bzw. Claude Sonnet oder Claude Haiku
- **API Key** — Dein eigener Schlüssel von OpenAI oder Anthropic. Wechselst du den Anbieter, trägst du einen neuen ein
- **System-Prompt** — Wie sich die KI im Chat verhalten soll
- **KI-Chat Antworten** mit **Trigger-Wörter** — Der Bot antwortet nur, wenn eine Nachricht eines dieser Wörter enthält. Mindestens eines ist nötig

!!! info "Premium"
    KI-Antworten im Twitch-Chat mit eigenem API-Schlüssel gehören zu **Premium**.

## Account

Auf deiner **Profilseite** (Klick auf deinen Namen oder dein Bild oben rechts) findest du:

- **Konfiguration exportieren/importieren** — Backup deiner Bot-Einstellungen. Bei Twitch-Alerts sichert die Datei die Event-Nachrichten und welche Alerts auf **Aus** stehen. Gestaltung, Varianten, Alert-Boxen, eigene Bilder und Töne fehlen.
    - Der Import schaltet Overlays nie ein.
    - **Vorhandene aktualisieren** und **Überschreiben** stellen Alerts auf **Aus**, die in der Datei auf **Aus** stehen, auch im Overlay. Die Meldung nach dem Import nennt ihre Anzahl.
    - Beide heben **Aus** auf, wenn der Alert in der Datei auf **Nur Chat** oder **Overlay und Chat** steht. Dann kann Botly wieder Chat-Nachrichten senden.
    - **Überschreiben** hebt **Aus** auch auf, wenn die Datei für den Alert keine Auswahl enthält (z. B. eine ältere Datei), aber seine Event-Nachricht einschaltet.
    - **Zusammenführen** ändert nur Alerts, für die noch nichts eingestellt ist.
- **Datenexport (DSGVO)** — Deine gespeicherten Daten herunterladen. Daten deiner Zuschauer (gelöschte Nachrichten, Giveaway, Mitspieler) stehen dort zu deren Schutz nur als Anzahl oder gar nicht.
- **Account löschen** — Löschung beantragen: Dein Konto wird sofort gesperrt (keine Anmeldung, Bots gestoppt, Abos beendet) und im nächsten täglichen Löschlauf, in der Regel innerhalb von 24 Stunden, mit allen Daten endgültig gelöscht. Ein Widerruf ist nicht möglich. Gibst du eine E-Mail-Adresse an, bekommst du eine Bestätigung über den Antrag und eine über die Löschung.
