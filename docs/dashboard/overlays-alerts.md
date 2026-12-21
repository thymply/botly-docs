---
title: Overlays & Alerts
description: Alert-Boxen anlegen, ihren Overlay-Link in OBS als Browserquelle einbinden und Alerts für Twitch und YouTube je Box einstellen.
---

# Overlays & Alerts

Mit Overlays zeigt Botly Stream-Events wie neue Follower oder Superchats als Alert direkt in deinem Stream. Du brauchst dafür keine zusätzliche Software.

Alles läuft über **Alert-Boxen**. Eine Alert-Box ist eine Browserquelle in OBS mit eigenem Overlay-Link. In der Box legst du fest, welche Alerts sie zeigt und wie sie aussehen. Den Link erzeugt Botly automatisch, wenn du die Box anlegst.

!!! info "Ab Pro"
    Overlays und Alerts gibt es ab **Pro** (auch in **Premium**). Mit Pro hast du bis zu 3 Alert-Boxen, mit Premium bis zu 5. Im Free-Plan zeigt der Bereich **Alerts** den Hinweis „Overlays sind ab Pro verfügbar.“

## Schritt 1: Alert-Box anlegen

1. Öffne **Twitch Bot** → **Alerts** oder **YouTube Bot** → **Alerts**. Beide Bereiche zeigen dieselben Alert-Boxen.
2. Klicke auf **Neue Alert-Box**.
3. Trage unter **Name der Alert-Box** einen Namen ein, z. B. „Hauptszene“. Der Name ist Pflicht.
4. Wähle die **Leinwand** (siehe unten).
5. Klicke auf **Anlegen**.

Botly legt die Box zusammen mit ihrem Overlay-Link an. Deine erste Box wird die **Standard-Box**.

Über der Liste siehst du, wie viele Boxen du hast, z. B. „1 von 3 Alert-Boxen“.

### Leinwand

Die Leinwand ist die Fläche, auf der Botly die Alerts anordnet. Wähle dieselbe Größe wie die Browserquelle in OBS:

- **3840 × 2160 (4K)**: nur mit Premium, mit Pro gesperrt
- **2560 × 1440**
- **1920 × 1080** (vorgewählt)
- **1280 × 720**
- **1080 × 1920 (Hochformat)**
- **Eigene Größe**: mindestens 320 × 240, höchstens 2560 × 1440 bzw. im Hochformat 1440 × 2560; mit Premium bis 3840 × 2160 bzw. 2160 × 3840

Die Leinwand einer bestehenden Box änderst du im Alert-Editor in der Karte **Overlay-Link dieser Box** mit **Leinwand ändern**. Lade danach in OBS die Browserquelle neu (Rechtsklick → **Aktualisieren**).

Wechselst du von Premium zu Pro, bleibt eine schon gespeicherte 4K-Leinwand erhalten. Eine neue 4K-Größe kannst du dann nicht mehr einstellen.

## Schritt 2: Link kopieren und in OBS einbinden

1. Klicke bei der Box auf **Öffnen**. Der Alert-Editor öffnet sich.
2. Oben in der linken Spalte steht die Karte **Overlay-Link dieser Box**. Klicke auf **Link kopieren**.
3. Füge in OBS in deiner Szene eine neue Quelle vom Typ **Browser** hinzu.
4. Trage den kopierten Link als **URL** ein, dazu dieselbe Breite und Höhe wie die Leinwand, und bestätige.

Vom Link zeigt Botly nur die letzten vier Zeichen. So kann ihn niemand im Stream mitlesen, wenn dein Dashboard zu sehen ist.

Erlaubt dein Browser das Kopieren nicht, öffnet sich der Dialog **Link manuell kopieren**. Klicke dort auf **Link anzeigen** und kopiere den Link selbst. Zeige ihn dabei nicht im Stream.

In der Karte findest du außerdem:

| Anzeige / Knopf | Bedeutung |
|-----------------|-----------|
| **Zuletzt verbunden** | Wann der Link zuletzt geöffnet wurde, z. B. von OBS („Noch nie verbunden“, solange er nirgends eingebunden ist) |
| **Neu erzeugen** | Erzeugt nach einer Rückfrage einen neuen Link. Der alte funktioniert sofort nicht mehr, trage den neuen in OBS ein |
| **Leinwand ändern** | Ändert die Größe der Leinwand dieser Box |

!!! warning "Link geheim halten"
    Wer den Overlay-Link kennt, sieht deine Alerts. Zeige ihn nicht im Stream. Ist er doch öffentlich geworden, klicke auf **Neu erzeugen**.

!!! tip "Quelle sichtbar lassen"
    Ist bei der Browserquelle „Herunterfahren wenn nicht sichtbar“ aktiv, muss die Quelle in der aktiven Szene sichtbar sein, damit Alerts erscheinen.

## Schritt 3: Alerts in der Box einschalten

Im Alert-Editor stehen links unter dem Overlay-Link die Alert-Box und darunter die Alerts in zwei Gruppen: **Twitch** und **YouTube**. Die linke Spalte bleibt beim Scrollen stehen. Eine Box zeigt Alerts beider Plattformen. Wähle einen Alert aus. Rechts im Bereich **Allgemein** stellst du ein:

| Einstellung | Beschreibung |
|-------------|-------------|
| **Was soll passieren?** | Twitch: **Aus**, **Nur Chat** oder **Overlay und Chat**. YouTube: **Aus** oder **Overlay**. Die Auswahl gilt für alle Alert-Boxen |
| **Aktiv in dieser Box** | Zeigt diese Box den Alert? Der Schalter gilt nur für die gewählte Box und wirkt nur bei **Overlay und Chat** bzw. **Overlay** |
| **Dauer (Sekunden)** | Wie lange der Alert sichtbar bleibt, 2 bis 15 Sekunden. Die Dauer gilt in allen Alert-Boxen |
| **Bei verschenkten Abos nur den Geschenk-Alert zeigen** | Nur bei **Neues Abo** und **Sub-Geschenk**. Wirkt nur, wenn der Alert **Sub-Geschenk** eingeschaltet ist |
| **Test-Alert senden** | Sendet einen Test nach deiner gespeicherten Auswahl, siehe [Testen](#testen) |

Klicke danach auf **Speichern**.

!!! note "Neue Alerts starten ausgeschaltet"
    Neue Alerts stehen auf **Aus**. Wähle bei jedem Alert, den du nutzen willst, **Overlay und Chat** (YouTube: **Overlay**) oder **Nur Chat**.

### Aus, Nur Chat oder Overlay und Chat

| Auswahl | Was passiert |
|---------|--------------|
| **Aus** | Nichts im Overlay, nichts im Chat |
| **Nur Chat** (Twitch) | Botly sendet nur die Chat-Nachricht. Ist noch keine eingeschaltet, schaltet Botly sie beim Speichern ein |
| **Overlay und Chat** (Twitch) | Der Alert erscheint im Overlay. Die Chat-Nachricht kommt dazu, wenn sie eingeschaltet ist |
| **Overlay** (YouTube) | Der Alert erscheint im Overlay. Für YouTube gibt es keine Chat-Nachricht |

Ausnahme bei **Aus**: Die Antwort bei VIP auf Zeit kommt weiter in den Chat.

**Ohne Alert-Box:** Für **Nur Chat** brauchst du weder Alert-Box noch OBS. Klicke unter **Twitch Bot** → **Alerts** in der Karte **Nur Chat nutzen** auf **Chat-Nachrichten einrichten**.

### Alert-Typen

| Plattform | Typ | Standard-Dauer |
|-----------|-----|----------------|
| Twitch | Neuer Follower | 4 Sekunden |
| Twitch | Neues Abo | 6 Sekunden |
| Twitch | Sub-Geschenk | 6 Sekunden |
| Twitch | Cheer | 6 Sekunden |
| Twitch | Raid | 8 Sekunden |
| Twitch | Kanalpunkte | 4 Sekunden |
| YouTube | Superchat | 6 Sekunden |
| YouTube | Super-Sticker | 6 Sekunden |
| YouTube | Neues Mitglied | 5 Sekunden |

## Testen

Klicke im Alert-Editor bei einem Alert auf **Test-Alert senden**. Der Test folgt der gespeicherten Auswahl, klicke also zuerst auf **Speichern**:

- **Overlay und Chat:** Der Alert erscheint in der Browserquelle dieser Box, die Chat-Nachricht geht in den Chat.
- **Nur Chat:** Nur die Chat-Nachricht geht raus.
- **Overlay** (YouTube): Der Alert erscheint in der Browserquelle dieser Box.
- **Aus:** Der Knopf ist gesperrt.

Danach steht dort, was gesendet wurde. Ging etwas nicht raus, nennt Botly den Grund, z. B. wenn der Alert in dieser Box nicht aktiv oder seine Chat-Nachricht ausgeschaltet ist.

## Raid

Beim Twitch-Alert **Raid** stellst du zusätzlich ein, was im Chat passiert. Anfangs ist alles aus.

### Du wirst geraidet

| Einstellung | Beschreibung |
|-------------|-------------|
| **Automatischer Shoutout** | Twitch zeigt deinen Zuschauern den Kanal des Raiders. Mit **Ab Zuschauern** legst du fest, ab welcher Größe (vorgewählt: 5). Das geht auch ohne Chat-Nachricht |
| **Verzögerung des Shoutouts** | Mit **Von** und **Bis** wartet der Shoutout zufällig so viele Sekunden nach dem Raid, höchstens 5 Minuten. 0 bis 0 heißt sofort. Die Verzögerung der Nachricht stellst du getrennt ein, beide zählen ab dem Raid |
| **Verzögerung der Nachricht** | Die Chat-Nachricht kommt erst nach 0 bis 300 Sekunden. Mit **Von** und **Bis** wählt Botly die Zeit zufällig dazwischen |
| **Folgenachrichten** | Höchstens zwei weitere Nachrichten, je mindestens 5 Sekunden nach der vorigen. Alle Wartezeiten zusammen dauern höchstens 5 Minuten |

In den Chat-Nachrichten gehen neben `{user}` und `{viewers}` auch:

- `{raider_game}`: das zuletzt gespielte Spiel des Raiders
- `{raider_clip}`: ein zufälliger Clip aus seinen 20 meistgesehenen

Findet Botly nichts, bleibt die Stelle leer.

- **Grenzen von Twitch:** Ein Shoutout geht nur alle 2 Minuten, für denselben Kanal nur einmal pro Stunde und nur, während du live bist.
- **Neuer Raid:** Er beendet die laufenden Nachrichten. Startet der Bot neu, entfallen offene Nachrichten.
- **Testnachricht:** Sie kommt sofort und mit Beispielwerten, ohne Shoutout und ohne Folgenachrichten.

!!! tip "Kein Shoutout?"
    Zeigt Botly einen Hinweis auf eine fehlende Twitch-Freigabe, verbinde dein Streamer-Konto im Bereich **Bot-Konto** neu. Prüfe auch, ob dein Bot in deinem Kanal Moderator ist.

### Du raidest jemanden

Twitch nimmt deine Zuschauer automatisch mit. Wer nicht mitkommt, sieht mit dieser Nachricht im Chat, wohin es ging. Sie erscheint nur im Chat, nie im Overlay. Platzhalter: `{target}` (Name des Ziels), `{target_link}` (Link zum Kanal) und `{viewers}`. Sehr kleine Raids meldet Twitch nicht immer.

### Was die Auswahl beim Raid bewirkt

- **Aus** schaltet Nachricht, Shoutout, Folgenachrichten und die Nachricht bei deinen eigenen Raids ab.
- **Nur Chat** schaltet beim Speichern nur die Nachricht für eingehende Raids ein. Alles andere schaltest du selbst ein.

## Mehrere Alert-Boxen

Mit mehreren Boxen zeigst du Alerts an verschiedenen Stellen, z. B. in zwei Szenen. Jede Box hat ihren eigenen Link und ihre eigene Gestaltung.

Unter **Alerts** siehst du alle Boxen auf einen Blick. Je Box stehen dort:

- der Name, bei der Standard-Box mit dem Kennzeichen **Standard**
- wie viele Alerts je Plattform aktiv sind, z. B. „Twitch: 4 von 6 aktiv“
- das Ende des Links („Link …abcd“) und wann er zuletzt verbunden war
- die Leinwand
- die Knöpfe **Öffnen**, **Umbenennen** und **Löschen**

Ein Alert darf in mehreren Boxen aktiv sein. Dann erscheint er in jeder dieser Boxen, und die Übersicht warnt mit „In mehreren Boxen aktiv: …“.

**Standard-Box:** Nur die Standard-Box sendet Chat-Nachrichten zu Alerts. Ihre Chat-Nachrichten bearbeitest du deshalb nur dort. Die Standard-Box lässt sich nicht löschen.

**Box löschen:** Nach einer Rückfrage funktioniert der Overlay-Link der Box nicht mehr. Ihre eigene Gestaltung und ihre Dateien werden gelöscht. Alerts, die danach in keiner Box mehr aktiv sind, nennt Botly in der Meldung.

**Grenze:** Wechselst du von Premium zu Pro und hast mehr als 3 Boxen, bleiben alle Boxen erhalten. Neue Boxen legst du erst an, wenn du unter der Grenze bist.

## Ohne Alert-Editor (Pro)

Auch mit Pro öffnest du jede Box mit **Öffnen**. Dort gehen **Allgemein** (Was soll passieren?, Aktiv, Dauer, Test), die Chat-Nachricht und der Overlay-Link. Die Gestaltung (Vorschau, Varianten, Texte, Bilder, Töne) gibt es mit Premium.

Auf schmalen Bildschirmen, z. B. am Handy, gehen Ein- und Ausschalten, Dauer, Test und der Overlay-Link ebenfalls. Zum Gestalten öffne Botly im Browser am Computer.

## Alerts gestalten (Alert-Editor)

!!! info "Premium"
    Die Gestaltung im Alert-Editor ist im **Premium**-Plan enthalten. Mit Pro zeigt der Editor an dieser Stelle den Hinweis zum Upgrade.

Öffne die Box mit **Öffnen** und wähle links den Alert. In der Mitte siehst du die Vorschau, rechts stellst du für diesen Alert in Bereichen zum Aufklappen ein:

| Bereich | Einstellung |
|---------|-------------|
| **Variante und Vorlagen** | **Varianten** des Alerts und **Vorlagen**. Ein Klick auf eine Vorlage übernimmt Schrift und Farbe von Titel und Nachricht, die übrigen Farben, Bewegung und Form. Texte, Position, Bild und Ton bleiben |
| **Texte** | **Titel** (bis 80 Zeichen) und **Nachricht** (bis 200 Zeichen, höchstens 3 Zeilen), je mit dem Schalter **Standard von Botly**. Ein leeres Feld zeigt im Alert an dieser Stelle nichts. Unter jedem Feld liegt ein eigener Teil **Schrift und Stil** (siehe unten) |
| **Layout** | Karte **Aussehen**: **Position** (neun Stellen, z. B. „Oben Mitte“ oder „Unten rechts“), **Hintergrundfarbe** und **Deckkraft des Hintergrunds**. Karte **Bewegung und Form**: Einblenden, Ausblenden, Eckenradius, Innenabstand, Rahmen (Breite, Art und **Rahmenfarbe**) und Größe der Karte |
| **Bild und Ton** | Eigenes Bild hochladen (PNG, JPEG, GIF oder WebP, höchstens 5 MB und 4096 × 4096 Pixel), Schalter **Bild anzeigen**. Mit **Bild zuschneiden** wählst du Ausschnitt, Vergrößerung und Form (wie das Bild, quadratisch oder rund). Deine Datei bleibt unverändert. Dazu eine eigene Grafik als Hintergrund- oder Rahmengrafik. Ton: **Standard-Ton**, **Kein Ton** oder **Eigener Ton** (MP3, OGG oder WAV, höchstens 2 MB), dazu die **Lautstärke** |

### Varianten

Varianten gehören zum Alert-Editor (Premium). Ein Alert hat eine oder mehrere davon. Alle funktionieren gleich, auch die erste: Du kannst jede umbenennen, ausschalten, duplizieren oder löschen.

- **Mit Bedingung:** Die Variante gilt nur, wenn die Bedingung passt, z. B. ab 1000 Bits.
- **Ohne Bedingung:** Passt keine Bedingung, wählt Botly zufällig eine dieser Varianten. Ab zwei solchen Varianten stellst du mit **Häufigkeit im Zufall** ein, wie oft jede drankommt.
- **Nachricht im Chat** (Twitch): **Wie beim Alert**, **Eigene Nachricht** oder **Keine Nachricht**.

Passt keine eingeschaltete Variante, zeigt der Alert nichts an und sendet keine Chat-Nachricht. Dasselbe gilt, wenn du die letzte Variante löschst. Ausnahme: Die Antwort bei VIP auf Zeit kommt weiter in den Chat.

!!! note "Bedingung für Monate"
    Neue Abos auf Twitch und neue Mitglieder auf YouTube bringen keine Monatszahl mit. Eine Variante mit einer Bedingung für Monate trifft bei ihnen deshalb nie zu, auch nicht „ab 1 Monat“. Lege dafür eine Variante ohne Bedingung an.

Mit Pro ohne Alert-Editor wirken nur die Varianten einzelner Belohnungen beim Alert **Kanalpunkte**. Ohne passende Variante erscheint der Alert dort wie gewohnt.

Je Alert sind bis zu 11 Varianten möglich, beim Alert **Kanalpunkte** bis zu 61.

Die frühere Standard-Gestaltung ist jetzt die erste Variante. Deine Alerts sehen aus wie bisher.

### Schrift und Stil für Titel und Nachricht

Titel und Nachricht stellst du getrennt ein. Unter dem Feld **Titel** liegt der Teil **Schrift und Stil des Titels**, unter **Nachricht** der Teil **Schrift und Stil der Nachricht**. Beide sind zugeklappt, ein Klick auf die Überschrift öffnet sie. Darin stellst du ein:

- **Schrift** (beim Titel mit einer Vorschauzeile darunter) und **Schriftgröße** (50 bis 200 %)
- **Stärke des Titels** (Normal, Halbfett, Fett) bzw. **Fett** bei der Nachricht, dazu **Kursiv** und **Durchgestrichen**
- **Ausrichtung** links, Mitte oder rechts. Sie richtet die Zeile innerhalb der Karte aus; wo die Karte steht, stellst du unter **Layout** → **Aussehen** mit **Position** ein. Ein Bild oben richtet sich nach der Nachricht.
- **Schatten**: **Kein Schatten**, **Weich** oder **Stark**
- **Umriss** von 0 bis 3 px mit **Farbe des Umrisses**

Die **Textfarbe** wählst du in der Farbleiste am Textfeld. Die Zeile darüber nennt, was gefärbt wird: deine Markierung, ein Platzhalter, der ganze oder der übrige Text.

Bestehende Alerts sehen aus wie bisher: Der Titel übernimmt Schrift, Größe, Ausrichtung und die frühere Akzentfarbe. Nach der Umstellung lade die Browserquelle in OBS einmal neu.

**Schriften:** Systemschrift, DM Sans, Sora, Serifenschrift, Festbreitenschrift, Montserrat, Poppins, Bebas Neue, Bangers, Press Start 2P, Orbitron und Permanent Marker. Jede Schrift erscheint in der Auswahl in ihrem eigenen Aussehen, die Zeile darunter zeigt deinen Titel als Vorschau. Bebas Neue und Bangers schreiben nur Großbuchstaben. Alle Schriften liegen auf dem Botly-Server, das Overlay lädt nichts von Dritten nach.

Klicke danach auf **Speichern**. Mit **Test-Alert senden** prüfst du den gespeicherten Stand in OBS. **Zurücksetzen** stellt den Standard-Look der offenen Variante wieder her und löscht ihr Bild, ihren Ton und ihre eigene Grafik.

Eine neue Box nutzt zuerst die Gestaltung der Standard-Box. Beim ersten Speichern bekommt sie eine eigene Kopie, die Standard-Box bleibt unverändert.

### Variablen

In den Vorlagen setzt Botly echte Werte ein, z. B. den Namen der Person, die gefolgt ist. Ein Klick auf eine Variable fügt sie an der Cursorposition ein.

| Typ | Variablen |
|-----|-----------|
| Neuer Follower | `{user}` |
| Neues Abo | `{user}`, `{months}`, `{tier}` |
| Sub-Geschenk | `{user}`, `{amount}`, `{tier}` |
| Cheer | `{user}`, `{amount}`, `{message}` |
| Raid | `{user}`, `{viewers}` |
| Kanalpunkte | `{user}`, `{reward}`, `{cost}`, `{input}` |
| Superchat | `{user}`, `{amount}`, `{currency}`, `{message}` |
| Super-Sticker | `{user}`, `{amount}`, `{currency}` |
| Neues Mitglied | `{user}`, `{months}` |

Beispiel: `{user} hat {amount} Bits gecheert!`

!!! note "Ton in der Vorschau"
    Die Vorschau im Alert-Editor zeigt Beispielwerte ohne Ton. Prüfe den Ton mit **Test-Alert senden** in deiner OBS-Browserquelle.

### Nach einem Wechsel aus Premium

Wechselst du von Premium auf Pro oder Free, zeigen deine Alerts wieder den Standard-Look. Deine Gestaltung bleibt gespeichert und gilt wieder, sobald du erneut Premium hast. Deine hochgeladenen Dateien siehst du unter **Alerts** in der Karte **Hochgeladene Dateien** und kannst sie dort löschen.

## Overlay-Links von früher

Hattest du schon Overlay-Links, bevor es Alert-Boxen gab, macht Botly beim ersten Öffnen von **Alerts** aus jedem Link eine eigene Alert-Box. Die Adresse bleibt gleich, deine OBS-Quellen zeigen dieselben Alerts wie vorher. Dein ältester Link wird die Standard-Box. Das gilt auch, wenn du dadurch mehr Boxen hast, als dein Tarif erlaubt.

## Wechsel auf Free

Fällt dein Abo auf den Free-Plan zurück, widerruft Botly deine Overlay-Links. Deine Alert-Boxen bleiben erhalten und erscheinen unter **Alerts** ausgegraut. Nach einem erneuten Upgrade bekommt jede Box beim Öffnen von **Alerts** automatisch einen neuen Link. Kopiere ihn im Alert-Editor und trage ihn in OBS neu ein.

Probleme? Siehe [FAQ: Alerts werden nicht angezeigt](../faq.md#alerts-werden-nicht-angezeigt).
