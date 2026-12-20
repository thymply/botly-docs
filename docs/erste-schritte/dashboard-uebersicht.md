---
title: Dashboard-Übersicht
description: Navigation, Aufbau und die wichtigsten Bereiche des Botly-Dashboards.
---

# Dashboard-Übersicht

Das Dashboard ist deine Zentrale — hier verwaltest du alle Bots, Features und Einstellungen.

## Aufbau

Das Dashboard besteht aus drei Bereichen:

### Header

Ganz oben findest du:

- **Botly-Logo** — Klick führt zur Startseite
- **Navigation** — Dashboard, Features, Docs
- **Plattform-Badge** — Zeigt die aktuelle Plattform (Twitch/YouTube/Discord)
- **Entity-Switcher** — Wechsle zwischen Servern, Kanälen, Bots
- **Sprache** — DE/EN Umschalter
- **Profil** — Account-Infos, Verknüpfungen, Logout

### Sidebar (links)

Die Sidebar zeigt alle verfügbaren Features für die aktuell gewählte Plattform:

- **Farbiger Punkt** (in deiner Akzentfarbe) = Feature eingeschaltet
- **Grauer Punkt** = Feature ausgeschaltet
- **Kein Punkt** = Eintrag ohne An/Aus (z. B. Bot-Konto, Gelöschte Nachrichten)

Die Features sind in Kategorien gruppiert (z.B. "Features", "Streaming", "Einstellungen").

### Content (Mitte)

Der Hauptbereich zeigt die Einstellungen des ausgewählten Features. Hier passiert die eigentliche Arbeit — Commands erstellen, AutoMod konfigurieren, Giveaways starten.

<!-- Screenshot: Dashboard mit Sidebar, Header und Content -->

## Plattform wechseln

Botly verwaltet drei Plattformen in einem Dashboard:

1. **Discord** — Server-Verwaltung, Welcome, AutoMod, Reaction Roles
2. **Twitch Bot** — Commands, Counter, AutoMod, Giveaways, Alerts
3. **YouTube Bot** — Live-Erkennung, AutoMod, geteilte Commands

Zum Wechseln klicke auf den **Plattform-Badge** im Header oder nutze die Plattform-Karten der Übersicht.

!!! info "Geteilte Features"
    Einige Features (Commands, Counter, Giveaways) können für **beide** Chat-Plattformen gleichzeitig aktiv sein. Der Platform-Selector im jeweiligen Feature zeigt dir die Optionen: Twitch, YouTube oder Beide.

## Adresse je Bereich

Jeder Bereich im Dashboard hat eine eigene Adresse in der Adresszeile deines Browsers, zum Beispiel `/twitch/commands`, `/youtube/giveaway` oder bei Discord `/discord/<Server-ID>/welcome`. Bearbeitest du als Editor den Kanal eines anderen Streamers, steht sein Kanal in der Adresse, z. B. `/twitch/kanal/<Name>/commands`.

- **Lesezeichen:** Speichere einen Bereich als Lesezeichen und öffne ihn später direkt.
- **Neuladen:** Nach dem Neuladen bist du wieder im selben Bereich. Das gilt auch beim Wechsel der Sprache.
- **Zurück und Vor:** Die Knöpfe deines Browsers springen zwischen den Bereichen, die du geöffnet hast. Hast du ungespeicherte Änderungen, fragt Botly vorher nach.
- **Anmeldung:** Öffnest du eine Adresse ohne Anmeldung und meldest dich gleich danach an, bringt dich Botly in diesen Bereich.

Gehört eine Adresse zu einem Kanal oder Server, auf den du keinen Zugriff hast oder den Botly nicht kennt, öffnet Botly die nächsthöhere Ebene und zeigt einen Hinweis.

## Übersicht

Nach dem Login landest du auf der **Übersicht**. Sie zeigt dir, wie deine Plattformen eingerichtet sind und was als Nächstes ansteht.

### Plattform-Karten

Oben stehen drei Karten: **Discord**, **Twitch** und **YouTube**. Ein Klick auf eine Karte öffnet die Plattform. Unter dem Namen zeigt jede Karte den Zustand:

- **Verbunden** oder **Nicht verbunden** (bei Twitch und YouTube mit dem Kanalnamen)
- **Twitch:** welcher Bot gewählt ist (eigenes Bot-Konto oder myBotly) und ob er gerade im Chat deines Kanals ist (**Im Chat** oder **Nicht im Chat**, mit Pro oder Premium)
- **YouTube:** ob der YouTube-Bot läuft (mit Pro oder Premium)
- **Discord:** auf wie vielen deiner Server Botly eingerichtet ist
- **Hinweis:** wie viele Warnungen in den nächsten Schritten zu dieser Plattform stehen
- **Als Editor:** die Kanäle oder Server, die du für andere verwaltest

### Nächste Schritte

Unter den Karten steht die Liste **Nächste Schritte** mit dem Stand "x von y erledigt":

- **Erledigte Punkte** sind grau und haben einen grünen Punkt.
- **Hinweise und offene Punkte** stehen oben und haben einen Link **Öffnen**. Er führt direkt in den passenden Bereich, zum Beispiel in den Bereich Bot-Konto oder zu den Commands.
- **Hinweise** (gelb) erklären, was fehlt, und haben ebenfalls einen Link.
- Konnte ein Punkt gerade nicht geprüft werden, steht das darunter.

Die Liste schaltet nichts selbst ein oder aus. Du entscheidest im jeweiligen Bereich, was du änderst.

Geprüft werden unter anderem: Twitch-Kanal und Bot-Konto verbunden, Bot ist Moderator in deinem Kanal, Bot ist im Chat verbunden, YouTube-Kanal verbunden und YouTube-Bot läuft, Discord-Konto verbunden, Botly auf einem deiner Server eingerichtet, Bot-Rechte und Rollen-Reihenfolge je Server, Alert-Box angelegt und erster eigener Command. Punkte, die nur mit Pro oder Premium gehen, erscheinen im Free-Tarif nicht.

### Erneut prüfen

Der Knopf **Erneut prüfen** fragt den aktuellen Stand neu ab und lädt dabei auch deine Discord-Serverliste neu. Danach ist er kurz gesperrt (etwa 15 Sekunden). Klickst du zu früh, siehst du an der Liste einen Hinweis, dass du kurz warten sollst.

### Twitch: Bot im Chat

Hast du ein Bot-Konto oder myBotly gewählt, prüft die Übersicht, ob der Bot gerade im Chat deines Kanals verbunden ist. Ohne Verbindung liest der Bot keine Befehle und sendet keine Nachrichten. Dann steht dort der Hinweis "Bot ist nicht in deinem Chat verbunden".

Botly verbindet den Bot oft innerhalb weniger Minuten selbst neu. Klicke danach auf **Erneut prüfen**. Bleibt der Hinweis:

- **Eigenes Bot-Konto:** Verbinde es im Bereich **Bot-Konto** neu.
- **myBotly:** Verbinde im Bereich **Bot-Konto** ein eigenes Bot-Konto oder melde den Fehler über **Wunsch oder Fehler** oben im Dashboard.

Der Link **Öffnen** führt in den Bereich **Bot-Konto**.

### Discord: Rechte und Rollen

Fehlen Botly auf einem Server Rechte, steht in der Liste zum Beispiel "Botly fehlen Rechte auf Mein Server: Nachrichten verwalten". Gib der Botly-Rolle diese Rechte in den Discord-Servereinstellungen unter **Rollen**.

Botly kann eine Rolle nur vergeben, wenn seine höchste Rolle darüber steht. Vergibt Botly bei dir Rollen (Rolle beim Beitritt, Reaction Roles, Button-Rollen, Live-Rolle), ziehe die Botly-Rolle so: **Servereinstellungen → Rollen → Botly-Rolle nach oben ziehen**, über alle Rollen, die Botly vergeben soll.

Die Übersicht prüft das je Server für alle Rollen, die Botly dort vergibt (die Rolle beim Beitritt nur, wenn sie eingeschaltet ist). Mögliche Hinweise:

- **"Bot-Rolle steht unter Mitglied (Rolle beim Beitritt) auf Mein Server":** Die Rolle steht gleich hoch oder höher als die höchste Botly-Rolle. Ziehe die Botly-Rolle darüber.
- **"Rolle … gibt es auf Mein Server nicht mehr":** Die Rolle wurde in Discord gelöscht. Wähle im Bereich eine vorhandene Rolle oder entferne die Einstellung.
- **Botly fehlt das Recht Rollen verwalten:** Ohne dieses Recht vergibt Botly keine Rollen. Gib es der Botly-Rolle unter **Rollen**.

Der Link **Öffnen** führt in den Bereich, aus dem die Rolle kommt (Willkommensnachrichten, Reaction Roles oder Live-Ankündigungen). Passt alles, steht dort "Rollen-Reihenfolge passt auf Mein Server".

!!! info "Discord-Details"
    Details zu einem Discord-Server (zum Beispiel fehlende Rechte) zeigt die Übersicht nur für Server, die beim Laden der Serverliste gerade geprüft wurden. Steht dort "Serverliste noch nicht geprüft", öffne die Serverliste oder klicke auf **Erneut prüfen**.

In der Sidebar findest du außerdem: Clips Dashboard, Einladungscode, Abonnement und [**Botly empfehlen**](#botly-empfehlen). Overlay-Links findest du in den Alert-Boxen unter **Twitch Bot** → **Alerts** bzw. **YouTube Bot** → **Alerts**.

## Botly empfehlen

Du empfiehlst Botly gern weiter? Unter **Botly empfehlen** (unten in der Sidebar oder direkt unter [botly.thymply.de/promo](https://botly.thymply.de/promo){ target="_blank" rel="noopener" }) findest du fertige Bilder und eine Einblendung für deinen Stream. Die Seite geht auch ohne Anmeldung.

**Stream-Assets:** drei fertige Twitch-Panels und das Botly-Logo ohne Hintergrund, als PNG oder SVG. Für die Panels auf Twitch nimmst du PNG.

**Einblendung für OBS:** ein kleiner Hinweis auf Botly, für Twitch und YouTube gleich. Texte und Adresse gibt Botly vor, alles andere stellst du ein:

| Einstellung | Auswahl |
|-------------|---------|
| **Format** | **Kompakt**, **Breit**, **Logo mit Adresse** oder **Nur Logo** |
| **Aussehen** | **Mit Hintergrund und Rahmen** oder **Durchsichtig, ohne Rahmen** |
| **Anzeige** | **Ab und zu, je 15 Sekunden** oder **Dauerhaft sichtbar** |
| **Einblenden** | Von links, rechts, oben oder unten, oder **Nur einblenden** |
| **Wiederholen alle (Minuten)** / **Erstes Mal nach (Sekunden)** | 1 bis 120 Minuten und 0 bis 3600 Sekunden, nur bei **Ab und zu, je 15 Sekunden** |
| **Größe (Prozent)** | 50 bis 200 |
| **Sprache der Einblendung** | Deutsch oder Englisch, nur bei **Kompakt** und **Breit** |

So kommt sie in OBS:

1. Stelle die Einblendung ein und klicke bei **Dein Link für OBS** auf **Kopieren**.
2. Füge in OBS eine neue Quelle vom Typ **Browser** hinzu.
3. Trage den Link als **URL** ein, dazu Breite und Höhe, die auf der Seite stehen.
4. Ziehe die Quelle im Bild an ihren Platz und in der Liste ganz nach oben.

Alle Einstellungen stecken im Link. Änderst du etwas, trage in OBS den neuen Link und die neuen Maße ein. Deinen bisherigen Link kannst du auf der Seite einfügen, dann übernimmt sie seine Einstellungen.

## Sprache umschalten

Botly ist auf Deutsch und Englisch verfügbar. Zum Umschalten:

1. Klicke auf **DE** oder **EN** im Header (oben rechts)
2. Die Seite wird sofort in der neuen Sprache geladen

Die Einstellung wird als Cookie gespeichert und bleibt beim nächsten Besuch erhalten.

## Tipps

!!! tip "Tastenkürzel"
    Drücke die **Zurück**-Taste deines Browsers oder klicke auf den "← Zurück" Link um zur vorherigen Seite zu navigieren.

!!! tip "Unsaved Changes"
    Wenn du Einstellungen geändert aber noch nicht gespeichert hast, warnt dich Botly bevor du die Seite verlässt.
