---
title: Account erstellen
description: Login mit Twitch, YouTube oder Discord — in wenigen Sekunden zum Botly-Account.
---

# Account erstellen

Du brauchst kein separates Konto. Logge dich einfach mit einer deiner Streaming-Plattformen ein — Botly erstellt deinen Account automatisch.

## Login-Optionen

Botly unterstützt drei OAuth-Anbieter:

| Plattform | Was wird verbunden |
|-----------|-------------------|
| **Discord** | Dein Discord-Account + Server-Zugriff |
| **Twitch** | Dein Twitch-Account + Kanal-Zugriff |
| **Google** | Dein YouTube-Kanal |

!!! tip "Empfehlung: Discord zuerst"
    Starte mit Discord — die meisten Features (Welcome, AutoMod, Reaction Roles, Live-Ankündigungen) laufen über deinen Discord-Server. Twitch und YouTube kannst du danach jederzeit verknüpfen.

## So erstellst du deinen Account

1. Öffne [botly.thymply.de](https://botly.thymply.de)
2. Klicke auf **Login** (oben rechts)
3. Wähle eine Plattform (Discord, Twitch oder Google)
4. Autorisiere Botly auf der Plattform-Seite
5. Du wirst zurück zum Dashboard geleitet — fertig!

<!-- Screenshot: Login-Seite mit drei Buttons -->

## Was passiert beim ersten Login?

Beim ersten Login erstellt Botly automatisch:

- Deinen **Botly-Account** (verknüpft mit der gewählten Plattform)
- Eine **Free-Subscription** (kostenlos, sofort aktiv)
- Die **Bot-Konfiguration** (leere Datenbank für deine Commands, Counter etc.)

Danach führt dich ein kurzer Assistent durch das Verbinden deiner Konten (Twitch, YouTube, Discord). Weitere Einrichtung nimmt er dir nicht ab — die machst du im Dashboard.

!!! note "Neue Konten starten mit allem aus"
    AutoMod-Filter (auch der Spam-Filter), die Standard-Befehle (`!commands`, `!title`, `!game`, `!uptime`, `!followage`, `!accountage`, `!watchtime`, `!permit`) und die Mitspieler-Liste (`!joinlist`) sind bei neuen Konten ausgeschaltet. Du schaltest sie im Dashboard einzeln ein: unter **AutoMod**, **Commands** → **Default Commands** und **Mitspieler**.

## Weitere Plattformen verknüpfen

Nach dem ersten Login kannst du weitere Plattformen verknüpfen:

1. Klicke auf dein **Profilbild** (oben rechts)
2. Unter **Verknüpfte Accounts** siehst du alle Plattformen
3. Klicke auf **Verbinden** neben der gewünschten Plattform
4. Autorisiere Botly

!!! info "Ein Account, alle Plattformen"
    Egal mit welcher Plattform du dich einloggst — du landest immer im selben Account. Alle Verknüpfungen bleiben erhalten.

## Berechtigungen (Scopes)

Botly fragt nur die Berechtigungen an, die es braucht:

**Discord:** Server lesen, Nachrichten senden, Rollen verwalten, Mitglieder sehen

**Twitch:** Chat lesen/schreiben, Kanal-Infos lesen, Clips erstellen, Moderations-Aktionen

**YouTube:** Kanal-Infos lesen, Live-Chat lesen/schreiben

!!! note "Datenschutz"
    Botly speichert nur die nötigen Daten (User-ID, Display-Name, Token). Tokens werden verschlüsselt gespeichert. Details in der [Datenschutzerklärung](../rechtliches/datenschutz.md).

## Häufige Fragen

??? question "Kann ich meinen Account löschen?"
    Ja. Klicke oben auf deinen Namen, um dein **Profil** zu öffnen. Dort findest du die Karte "Account löschen". Nach der Bestätigung ist dein Account sofort gesperrt: Du kannst dich nicht mehr anmelden, deine Bots stoppen und laufende Abos enden. Im nächsten täglichen Löschlauf, in der Regel innerhalb von 24 Stunden, löscht Botly den Account und alle Daten. Das lässt sich nicht rückgängig machen. Trägst du im Dialog eine E-Mail-Adresse ein (freiwillig), bekommst du eine Bestätigung über den Antrag und eine zweite, sobald die Löschung durchgeführt ist. Lade vorher bei Bedarf deine DSGVO-Auskunft herunter.

??? question "Was passiert wenn ich eine Plattform entknüpfe?"
    Die Bot-Konfiguration für diese Plattform bleibt erhalten. Du kannst sie jederzeit wieder verknüpfen und deine Einstellungen sind noch da. Beim Trennen von Twitch oder YouTube widerruft Botly zusätzlich den Zugriff bei der Plattform. Beim Trennen von Twitch endet VIP auf Zeit bei deinen Zuschauern sofort.
