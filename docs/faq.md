---
title: FAQ & Troubleshooting
description: Häufige Fragen und Lösungen für bekannte Probleme.
---

# FAQ & Troubleshooting

Antworten auf die häufigsten Fragen und Lösungen für bekannte Probleme.

---

## Bot reagiert nicht im Chat

??? question "Der Bot ist online, antwortet aber nicht auf Commands"
    **Prüfe diese Punkte:**

    1. **Verbindung** — Zeigt das Dashboard oben den Hinweis **Verbindung neu herstellen**? Dann klicke dort auf **Neu verbinden**
    2. **Command aktiviert?** — Toggle in der Command-Liste prüfen
    3. **Cooldown** — Warte die eingestellten Sekunden ab und versuche es erneut
    4. **Richtiger Kanal** — Ist der Bot im richtigen Twitch-Kanal?
    5. **User-Level** — Hat der testende User die nötige Berechtigung?
    6. **Plattform** — Ist der Command auf der richtigen Plattform aktiv (Twitch/YouTube)?

    Falls nichts hilft: Prüfe unter **Twitch Bot** → **Bot-Konto**, welcher Bot in deinem Chat schreibt. Nutzt du **myBotly**, muss der Account in deinem Kanal Moderator sein (`/mod mybotly`), sonst greifen Follower- oder Sub-only-Sperren. Außerdem darf myBotly ohne Moderator-Rechte höchstens 20 Nachrichten je 30 Sekunden senden, als Moderator 100. Fehlen Antworten oder kommen sie verspätet, mache myBotly zum Moderator.

## Alerts werden nicht angezeigt

??? question "Alerts werden ausgelöst, aber im Stream nicht sichtbar"
    Alerts laufen über **Overlays** (ab Pro): Jede Alert-Box hat einen Overlay-Link, den du als Browser-Source in deine Streaming-Software einfügst. Die ausführliche Anleitung findest du unter [Overlays & Alerts](dashboard/overlays-alerts.md).

    **Prüfe diese Punkte:**

    1. **Alert-Box angelegt?** — Unter **Alerts** (Twitch- oder YouTube-Sektion) legst du mit **Neue Alert-Box** eine Box an. Ihr Link entsteht dabei automatisch
    2. **Browser-Source eingerichtet?** — Öffne die Box mit **Öffnen** und kopiere oben links mit **Link kopieren** ihren Link. Er muss als Browser-Quelle in deiner Streaming-Software eingetragen sein
    3. **Quelle sichtbar?** — Ist die Browser-Quelle in der aktiven Szene sichtbar?
    4. **Alert in der Box aktiv und gespeichert?** — Neu eingerichtete Alerts starten ausgeschaltet. Schalte im Alert-Editor bei jedem Alert, den du sehen willst, **Aktiv in dieser Box** ein und klicke auf **Speichern**
    5. **Richtige Box?** — Jede Box zeigt nur die Alerts, die in ihr aktiv sind. Prüfe, ob der Link in OBS zu dieser Box gehört (Ende des Links in der Übersicht unter **Alerts**)
    6. **"Herunterfahren wenn nicht sichtbar"** — Ist diese Option der Browser-Quelle aktiv, muss die Quelle sichtbar bleiben

    **Quick-Test:** Klicke im Alert-Editor beim jeweiligen Alert auf **Test-Alert senden** — der Alert sollte in der Browser-Source dieser Box erscheinen. Ist der Alert in dieser Box nicht aktiv, sendet Botly nichts und zeigt stattdessen den Hinweis "Dieser Alert ist in dieser Box nicht aktiv. Schalte „Aktiv in dieser Box“ ein und speichere, um ihn zu testen."

    !!! info "Bestehende Overlays"
        Hattest du schon vor den Alert-Boxen einen Overlay-Link, wird er zu einer Alert-Box mit derselben Adresse. Deine OBS-Quelle zeigt dieselben Alerts wie bisher.

## YouTube API Quota aufgebraucht

??? question "YouTube meldet 'quota exceeded' — was tun?"
    **Sofort-Maßnahme:** Warte bis Mitternacht Pacific Time — das Quota wird täglich zurückgesetzt.

    **Langfristig:**

    - Botly nutzt nur kostengünstige API-Calls (1 Unit). Normaler Betrieb verbraucht ca. 750 Units/Tag bei 5 Streamern

    Siehe auch: [YouTube Quota](integrationen/youtube.md)

## Twitch AutoMod vs. Botly AutoMod

??? question "Soll ich Twitchs AutoMod oder Botlys nutzen?"
    **Beides!** Die AutoMods ergänzen sich:

    - **Twitchs AutoMod** — Erkennt Beleidigungen, Hassrede, sexuelle Inhalte (ML-basiert)
    - **Botlys AutoMod** — Erkennt Spam, Links, Caps, Duplikate, Emote-Spam

    **Einziger Konflikt:** Der Link-Filter. Wenn du Botlys `!permit` System nutzen willst, deaktiviere Twitchs "Links von unbekannten Nutzern blockieren" und nutze nur Botlys Link-Filter mit Whitelist.

## Wie viele Commands kann ich erstellen?

??? question "Gibt es ein Limit für Commands?"
    **Nein!** Commands sind in jedem Plan unbegrenzt — auch im Free-Plan.

    Auch Auto-Timer an Commands sind unbegrenzt. Limits im Free-Plan gelten für: Countdowns (3), Counter (1), Editoren (1, alle Plattformen zusammen), Discord-Server (1) sowie je Discord-Server Reaction Role Panels (1), Temp-Voice-Trigger (1), Live-Ankündigungen (1 je Plattform, Twitch und YouTube getrennt) und geplante Nachrichten (3). Details: [Feature-Übersicht](erste-schritte/feature-uebersicht.md).

## Werden meine Daten gelöscht wenn ich kündige?

??? question "Was passiert mit meinen Einstellungen nach einer Kündigung?"
    **Nichts.** Deine Einstellungen bleiben gespeichert. Features die den Free-Plan übersteigen werden **deaktiviert**, nicht gelöscht. Wenn du wieder upgradest, ist alles noch da.

    Nur eine ausdrückliche **Account-Löschung** (im Profil, Karte „Account löschen“) entfernt deine Daten. Dein Konto wird dann sofort gesperrt und im nächsten täglichen Löschlauf, in der Regel innerhalb von 24 Stunden, gelöscht. Ein Widerruf ist nicht möglich.
