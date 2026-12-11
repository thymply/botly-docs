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
    Alerts laufen über **Overlays** (ab Pro): einen Overlay-Link, den du als Browser-Source in deine Streaming-Software einfügst. Die ausführliche Anleitung findest du unter [Overlays & Alerts](dashboard/overlays-alerts.md).

    **Prüfe diese Punkte:**

    1. **Overlay-Link erstellt?** — Unter **Tools** → **Overlays** erzeugst du den Link (der Bereich **Alerts** verlinkt dorthin über **Zu den Overlays**)
    2. **Browser-Source eingerichtet?** — Der Link muss als Browser-Quelle in deiner Streaming-Software eingetragen sein
    3. **Quelle sichtbar?** — Ist die Browser-Quelle in der aktiven Szene sichtbar?
    4. **Alert-Typ eingeschaltet und gespeichert?** — Neu eingerichtete Alerts starten ausgeschaltet. Schalte im Bereich **Alerts** der Twitch- bzw. YouTube-Sektion jeden Typ ein, den du sehen willst, und klicke auf **Speichern**
    5. **Richtiger Link?** — Dort legst du je Typ fest, welcher Overlay-Link ihn zeigt
    6. **"Herunterfahren wenn nicht sichtbar"** — Ist diese Option der Browser-Quelle aktiv, muss die Quelle sichtbar bleiben

    **Quick-Test:** Klicke im Bereich **Alerts** beim jeweiligen Typ auf **Test** — der Alert sollte in der Browser-Source erscheinen. Ist der Typ ausgeschaltet, sendet Botly nichts und zeigt stattdessen den Hinweis "Dieser Alert ist ausgeschaltet. Schalte ihn ein und speichere, um ihn zu testen."

    !!! info "Bestehende Overlays"
        Hattest du schon vor dieser Änderung einen Overlay-Link, bleiben deine Alerts so eingestellt wie bisher.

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

    Nur eine explizite **Konto-Löschung** (unter Abonnement → Konto) entfernt deine Daten — nach einer 30-tägigen Widerrufsfrist.
