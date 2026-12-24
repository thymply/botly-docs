# Changelog

Änderungen an Botly, chronologisch (neueste zuerst). Jeder Punkt nennt seine Art: **Neu**, **Verbessert** oder **Behoben**.

## 24.12.2026

- **Neu:** Twitch und YouTube: Mit Sound-Befehlen spielen Zuschauer per Chat-Befehl einen Ton in deinem Stream ab (ab Pro). Du legst fest, wer das darf, wie laut der Ton ist und wie lange der Befehl danach pausiert.
- **Neu:** Counter und Giveaway: Einen Zähler oder das laufende Giveaway zeigst du mit einem eigenen Link in OBS (ab Pro). Eigene Schrift und Farben gibt es mit Premium.
- **Neu:** Giveaway: Der Gewinner-Dialog zeigt das Profilbild. Auf Twitch steht dort auch, seit wann der Gewinner dir folgt.
- **Verbessert:** Bei jedem Link für OBS steht jetzt, welche Breite und Höhe du bei der Browserquelle einträgst.
- **Behoben:** AutoMod: Wechselst du beim Laden oder Speichern den Kanal, landen Wortliste und Link-Liste nicht mehr beim falschen Kanal.
- **Behoben:** Editoren: Im Kanal eines anderen landet jetzt auch „Von Twitch kopieren“ im YouTube-AutoMod dieses Kanals. Vorher hat es den AutoMod des eigenen Kanals überschrieben.
- **Behoben:** Editoren: Die KI-Einstellungen gelten immer für das eigene Konto und erscheinen im Kanal eines anderen deshalb nicht mehr.
- **Behoben:** Nach einem Wechsel des Kanals oder Discord-Servers bleiben keine Werte vom vorigen mehr stehen, zum Beispiel im AutoMod oder bei den Willkommensnachrichten.

## 21.12.2026

- **Neu:** Twitch: Beim Raid kannst du jetzt auch den automatischen Shoutout verzögern, mit einer Wartezeit von … bis … Sekunden. Nachricht und Shoutout stellst du getrennt ein.
- **Behoben:** Alerts: „Speichern“ im Alert-Editor sichert jetzt auch die Chat-Nachricht samt Shoutout und Wartezeiten. Vorher gingen diese Eingaben verloren, wenn du nur diesen Knopf benutzt hast.

## 20.12.2026

- **Neu:** Twitch: Beim Raid kann Botly automatisch einen Shoutout geben, die Nachricht verzögern und weitere folgen lassen. Raidest du selbst, postet Botly auf Wunsch den Link zum Ziel im Chat. Anfangs ist alles aus.
- **Neu:** Alerts: Du wählst je Alert, was passieren soll. Bei Twitch „Aus“, „Nur Chat“ oder „Overlay und Chat“, bei YouTube „Aus“ oder „Overlay“. Die Chat-Nachrichten bei Twitch gehen auch ganz ohne Alert-Box.
- **Neu:** Alerts: Im Editor schneidest du das Bild eines Alerts zu, mit Maus, Finger oder Tastatur, und zeigst es auf Wunsch quadratisch oder rund. Deine Datei bleibt unverändert.
- **Neu:** Twitch: Moderatoren können Titel und Spiel deines Kanals im Chat ändern, mit !settitle und !setgame. Anfangs ist das aus, du schaltest es bei den Commands unter „Chat-Verwaltung“ ein.
- **Neu:** Giveaway: Den Gewinner kannst du auf Twitch als farbige Ankündigung im Chat hervorheben, in allen Tarifen. Anfangs ist das aus. Du findest es in den Einstellungen unter „Gewinner-Nachricht“.
- **Neu:** Auto-Clip: Der Clip-Command bekommt auf Wunsch einen eigenen Antworttext mit dem Link zum Clip und einen wählbaren Absender. Als Stufe gibt es jetzt auch „Regular“. Ohne Änderung bleibt alles wie bisher.
- **Neu:** Clips Dashboard: Eine Clip-Abstimmung in Discord wird nach Ablauf automatisch ausgezählt. Botly postet den Gewinner im selben Kanal, bei Gleichstand alle. Ohne Stimmen gibt es keinen Gewinner.
- **Neu:** Botly empfehlen: Die neue Seite in der Seitenleiste hat fertige Twitch-Panels und eine Einblendung für OBS. Du wählst Format und Aussehen, fügst den Link in OBS ein und ziehst sie an ihren Platz.
- **Neu:** Alerts: Als Bild eines Alerts kannst du das Profilbild der Person wählen, zum Beispiel bei Abos, Raids oder Super Chats. Gibt es keins, erscheint dein eigenes Bild.
- **Neu:** Discord: Die Willkommenskarte begrüßt neue Mitglieder mit Profilbild und Namen. Wähle eine Vorlage oder ab Pro ein eigenes Hintergrundbild, das du direkt verschiebst und vergrößerst.
- **Neu:** Discord: Geburtstage haben einen eigenen Bereich. Mitglieder tragen Tag und Monat mit /birthday set ein, Botly gratuliert zur gewählten Uhrzeit im gewählten Kanal.
- **Neu:** Discord: Der AutoMod hat einen Filter für zu viele Großbuchstaben, mit Anteil, Mindestlänge und eigener Nachricht. Anfangs ist er aus.
- **Neu:** Alerts: Bestimmte Namen, Moderatoren, VIPs, Mitglieder oder Regulars bekommen eine eigene Gestaltung, einen eigenen Ton und auf Twitch eine eigene Chat-Nachricht (Premium).
- **Neu:** Twitch: Mit dem neuen Chat-Overlay zeigst du deinen Chat in OBS, in jedem Tarif. Einschalten, Link kopieren, fertig. Gelöschte Nachrichten verschwinden auch aus dem Stream.
- **Verbessert:** Alerts: „Test-Alert senden“ schickt genau das, was du eingestellt hast. Die Standard-Gestaltung ist jetzt eine normale Variante mit Name, Bedingung und Dauer, deine Alerts sehen aus wie bisher.
- **Verbessert:** KI-Antworten im Twitch-Chat gehören jetzt ohne Add-on zu Premium, mit deinem eigenen API-Schlüssel. Sie brauchen mindestens ein Trigger-Wort. Die KI-Moderation ist vorerst abgeschaltet.
- **Verbessert:** Twitch und YouTube: Botly speichert nicht mehr jede Chatnachricht. Aus dem Chat-Log wird „Gelöschte Nachrichten“: 7 Tage lang siehst du dort, wann und warum AutoMod gelöscht hat, den Text höchstens 24 Stunden.
- **Verbessert:** Trennst du Twitch von Botly, endet VIP auf Zeit bei deinen Zuschauern sofort. Die Anmeldung mit Twitch oder Google fragt deine E-Mail-Adresse nicht mehr ab.
- **Verbessert:** Feste Bot-Antworten im Chat und in Discord sowie das Dashboard kommen jetzt ohne Emojis aus. Nachrichten, die du selbst festlegst, bleiben unverändert.
- **Verbessert:** Emote-Auswahl: Sie zeigt die Emotes des gewählten Kanals und alle globalen von BTTV und 7TV, auch für YouTube. Neu gibt es sie bei Counter-, Countdown- und Giveaway-Nachrichten.
- **Verbessert:** Twitch: !title und !game nennen Titel und Spiel jetzt auch, wenn du offline bist, zum Beispiel „Offline (Titel: …)“. Das gilt auch für {title} und {game} in eigenen Commands.
- **Verbessert:** Commands, Counter, Countdowns, Clip-Command und Giveaway: Ist ein Name im Chat schon vergeben, sagt Botly vor dem Speichern, was dann passiert. Mit „Trotzdem speichern“ geht es weiter.
- **Verbessert:** Countdowns: Die Dauer geht von 1 bis 1440 Minuten, im Dashboard und im Chat, und Botly sagt dir, wenn ein Wert nicht passt. Der Cookie-Hinweis verdeckt den Speichern-Knopf nicht mehr.
- **Verbessert:** Editoren: Auf Discord gibt es eigene Rechte für geplante Nachrichten und Geburtstage. Die Emote-Auswahl steht jetzt an allen Nachrichtenfeldern, im Alert-Editor mit Emojis.
- **Behoben:** Commands: {followage}, {accountage} und {watchtime} stimmen jetzt auch, wenn Anzeigename und Login abweichen oder myBotly schreibt. {twitch:Name} erkennt wieder, ob ein Kanal live ist.
- **Behoben:** Commands: Aliase wirken jetzt auch im YouTube-Chat, Counter mit Großbuchstaben auch im Twitch-Chat. Der Import einer Sicherung behält den Absender des Giveaways.
- **Behoben:** Auto-Clip: Clips kommen jetzt immer aus dem Kanal, in dem sie ausgelöst wurden. Bei mehreren Kanälen oder ohne verbundenes Streamer-Konto konnte es vorher ein anderer Kanal sein.
- **Behoben:** YouTube: Fehlt beim Verbinden das Häkchen für den YouTube-Zugriff, erklärt Botly, was zu tun ist. AutoMod löscht Nachrichten jetzt auch, wenn der Zugang gerade abgelaufen war.
- **Behoben:** Discord: Im Audit-Log wirkt der Schalter für temporäre Voice-Kanäle jetzt.
- **Behoben:** Discord: Die Einstellungen im AutoMod wirken jetzt wie angezeigt, auch Zeitraum, ausgenommene Rollen und die Wortliste bei ausgeschaltetem Filter.

## 18.12.2026

- **Neu:** Commands: neue Vorlage „!botly“ für Twitch und YouTube. Sie füllt nur den Dialog, angelegt wird der Command erst mit „Speichern“.
- **Neu:** Discord: Der Auto-Wipe leert Kanäle jetzt wirklich, je Kanal mit Abstand, Uhrzeit und Nachricht danach. Vorhandene Einträge sind aus, bis du Kanal und ersten Termin bestätigst. Angepinnte Nachrichten bleiben.
- **Verbessert:** Übersicht: „Nächste Schritte“ lässt sich einklappen, Botly merkt sich deine Wahl. Ohne eigene Wahl ist die Karte beim Öffnen zu, wenn alles erledigt ist. Die Stream-Assets haben jetzt eine eigene Karte.
- **Verbessert:** Die Datenschutzerklärung ist aktualisiert (Stand 18. Dezember 2026): Der Browser merkt sich, ob „Nächste Schritte“ auf- oder zugeklappt ist.
- **Verbessert:** Clips Dashboard, Einladungscode, Abonnement und Profil zeigen jetzt dieselbe Seitenleiste wie die Übersicht. Du wechselst direkt zwischen Clips, Einladungscode und Abonnement.
- **Verbessert:** Alert-Editor: Textfarbe wählst du nur noch in der Farbleiste, für den ganzen Text oder einzelne Wörter. Für den Rahmen gibt es nur noch eine Farbe. Bestehende Alerts sehen aus wie bisher.
- **Behoben:** Clips Dashboard: Der Filter nach Kategorie funktioniert wieder, „Neueste zuerst“ und „Älteste zuerst“ sortieren alle geladenen Clips, und mit „Mehr laden“ blätterst du weiter.
- **Behoben:** Alert-Editor: Das Textfeld der Nachricht ist wieder sichtbar, auch wenn im Browser ein Werbeblocker läuft.

## 14.12.2026

- **Neu:** Giveaway: neue Art „Zufallszahl“ für Twitch oder YouTube. Wer zuerst die richtige Zahl aus deinem Bereich (Standard 1 bis 100) in den Chat schreibt, gewinnt; Broadcaster, Moderatoren und eigene Bot-Konten nehmen nicht teil.
- **Neu:** Alert-Editor: Titel und Nachricht stellst du jetzt getrennt ein, je mit eigener Schrift, Größe, Farbe, Ausrichtung, Schatten und Umriss. Bestehende Alerts sehen aus wie bisher. Lade die Browserquelle in OBS einmal neu.
- **Verbessert:** Account löschen: Der Antrag sperrt das Konto sofort, gelöscht wird es im nächsten täglichen Löschlauf, in der Regel innerhalb von 24 Stunden. Auf Wunsch bestätigen wir Antrag und Löschung per E-Mail.
- **Verbessert:** Die Datenschutzerklärung ist aktualisiert (Stand 14. Dezember 2026): Abschnitt Kontolöschung mit Bestätigungs-Mails.

## 13.12.2026

- **Neu:** Jeder Bereich im Dashboard hat eine eigene Adresse: Lesezeichen, Neuladen, Zurück und Vor bleiben im Bereich.
- **Neu:** Discord: eigene Befehle je Server. Du legst fest, in welchen Kanälen Botly antwortet und welche Rollen einen Befehl nutzen dürfen.
- **Neu:** Giveaway: neue Art „Aktive Chatter“ für Twitch und YouTube. Wer während des Giveaways im Chat schreibt, nimmt teil; Broadcaster, Moderatoren und eigene Bot-Konten nehmen nicht teil.
- **Neu:** Alert-Editor: Titel und Nachricht färbst du Wort für Wort, die Nachricht darf drei Zeilen haben. Eigene Titel erscheinen genau so, wie du sie schreibst. Lade die Browserquelle in OBS einmal neu.
- **Verbessert:** Overlay-Links stecken jetzt in deinen Alert-Boxen und entstehen beim Anlegen. Unter **Alerts** siehst du alle Boxen, die Alerts stellst du in der Box ein, samt Test in OBS. Die Seite „Tools“ entfällt.
- **Verbessert:** Reaktionen auf Kanalpunkte-Belohnungen stellst du jetzt an einem Ort ein: im Alert-Editor. Der Belohnungsdialog enthält nur noch die Twitch-Felder und VIP auf Zeit.
- **Verbessert:** Alert-Editor: Ein Klick in einen Platzhalter wie {user} färbt ihn ganz, der Overlay-Link steht oben links und die linke Spalte bleibt beim Scrollen stehen.
- **Verbessert:** Das Dashboard lässt sich mit der Tastatur und mit Vorlese-Programmen bedienen: Seitenleiste, Felder, Bot-Listen und Dialoge (Escape schließt).
- **Verbessert:** Die Datenschutzerklärung ist aktualisiert (Stand 13. Dezember 2026): Abschnitt Speicherung im Browser.

## 12.12.2026

- **Neu:** Kanalpunkte „VIP auf Zeit“: eigene Antworttexte für Mods und Streamer sowie für Zuschauer, die schon VIP sind. Die Kanalpunkte gehen in beiden Fällen zurück.
- **Neu:** Geplante Nachrichten im Discord: Botly sendet einen Text einmalig zu einem festen Zeitpunkt oder regelmäßig (alle 10 Minuten bis alle 30 Tage) in einen Kanal deines Servers. Free bis 3, Pro bis 25, Premium bis 50 je Server.
- **Verbessert:** Geplante Nachrichten im Discord haben jetzt eine eigene Hilfeseite, erreichbar über „Hilfe“ im Bereich.

## 11.12.2026

- **Neu:** Die Startseite heißt jetzt „Übersicht“: Je Plattform siehst du, ob alles verbunden ist und der Bot läuft, dazu eine Liste „Nächste Schritte“ mit direkten Links, auch für Bot-Rechte und Rollen-Reihenfolge im Discord.
- **Neu:** Overlays in 4K: Premium kann die Leinwand auf 3840 × 2160 (oder Hochformat 2160 × 3840) stellen.
- **Neu:** Alert-Editor als eigene Seite: große Vorschau mit Zoom, Bereiche zum Aufklappen, und die Hintergrundgrafik verschiebst und zoomst du direkt in der Vorschau (Premium, in der Beta auch Pro).
- **Neu:** Alert-Boxen: Verteile deine Alerts auf mehrere OBS-Quellen, je Box mit eigener Gestaltung (Pro bis 3, Premium bis 5 Boxen).
- **Neu:** Alert-Varianten senden auf Wunsch eine eigene Chat-Nachricht; Kanalpunkte-Antworten folgen der Variante der Belohnung.
- **Verbessert:** Das Dashboard wirkt einheitlicher: gleiche Überschriften auf allen Seiten, das Chat-Log im Stil der anderen Tabellen, die YouTube-Seitenleiste ist wie bei Twitch gegliedert.
- **Verbessert:** Alerts im Overlay spielen standardmäßig keinen Ton mehr. Im Alert-Editor (Premium) wählst du je Alert einen Ton, schon gewählte Töne bleiben.
- **Verbessert:** Startseite und Anmeldung aufgeräumt: Kleine Schrift ist besser lesbar, die Anmeldung steht mittig.
- **Verbessert:** Streamtitel (Twitch und YouTube) haben jetzt eine eigene Hilfeseite.

## 07.12.2026

- **Neu:** Streamtitel: Botly merkt sich deine bisherigen Titel mit Spiel, du speicherst Vorlagen und übernimmst einen Titel mit einem Klick (Twitch: Titel, Spiel und Tags).
- **Neu:** Kanalpunkte: Eine Belohnung kann VIP auf Zeit vergeben (Stunden, Tage, Streams oder Monate), danach entzieht Botly den VIP-Status wieder.
- **Neu:** Chat-Verwaltung: Streamer und Moderatoren legen Commands per !addcom, !editcom und !delcom an und pflegen Stammzuschauer und AutoMod-Filter im Chat. Einschalten kannst nur du als Inhaber.
- **Neu:** Öffentliche Befehlsliste: Als Inhaber schaltest du eine Seite mit den aktiven Befehlen deines Kanals frei; !commands verlinkt sie auf Twitch und YouTube.
- **Neu:** Discord-Willkommensnachrichten: Neue Mitglieder erhalten automatisch eine Rolle (Free eine, mit Pro oder Premium bis zu fünf).
- **Neu:** Discord: Live-Meldung, Ticket-Panel und Reaction Roles zeigen eine Vorschau wie in Discord, und eine Test-Live-Meldung lässt sich an deinen Server senden.
- **Neu:** AutoMod: Pro Filter kann der erste Verstoß nur eine Warnung auslösen. Die Warnung verfällt nach einer Zeit, die du selbst festlegst.
- **Neu:** Event-Nachrichten (Twitch): Bis zu zehn Texte je Event, mit Schwellen wie Monate, Anzahl Geschenk-Abos, Bits oder Zuschauer beim Raid.
- **Verbessert:** „Wunsch oder Fehler“ legt Wünsche im Forum #feature-requests und Fehlermeldungen im Forum #bug-reports des Botly-Discords an, jeweils mit passendem Schlagwort.
- **Verbessert:** Alert-Editor: Hintergrundbild ausrichten und einpassen, Kartengröße und Dauer je Variante festlegen, Hintergrund- und Rahmengrafik getrennt, Prime-Abo als Bedingung.
- **Verbessert:** Alert-Editor: Die Chat-Nachricht je Event stellst du jetzt direkt beim Gestalten ein, und jeder Kanalpunkte-Alert bekommt seine Belohnung zugewiesen.
- **Verbessert:** YouTube-AutoMod führt echte Timeouts aus (30 Sekunden, 5 oder 10 Minuten). Bestehende Einstellungen greifen erst, nachdem du die AutoMod-Seite gespeichert hast.
- **Verbessert:** Der Command-Dialog zeigt nur noch die wichtigsten Felder, alles andere steht unter „Erweitert“. Die dritte Vorlage ist jetzt !hug.
- **Verbessert:** Commands (Twitch): Im Reiter Default schaltet ein Knopf alle Standard-Befehle auf einmal ein.
- **Verbessert:** Formulare auf großen Bildschirmen sind höchstens 1000 Pixel breit und damit leichter zu lesen.
- **Verbessert:** Die öffentliche Startseite nennt jetzt auch Kanalpunkte, Discord-Tickets, Audit-Log, den Import aus Nightbot, Moobot und StreamElements sowie Deutsch und Englisch.
- **Verbessert:** Datenschutzerklärung und Nutzungsbedingungen sind aktualisiert (Stand 6. Dezember 2026).
- **Verbessert:** Sicherheit verbessert.
- **Behoben:** {watchtime} zählt nur noch die Zeit im laufenden Stream; außerhalb eines Streams zeigt der Command „Offline“.
- **Behoben:** Eigene Bot-Konten lösen keine Moderator-Befehle mehr aus, und beim Giveaway bekommt dein Bot-Konto keine Moderator-Rolle mehr.
- **Behoben:** Der Pause-Schalter bei Live-Ankündigungen wirkt jetzt auch für Twitch-Streamer und schon beim ersten Klick.
- **Behoben:** Antworten des Bots auf Chat-Befehle erscheinen im gemeinsamen Twitch-Chat („Stream Together“) wieder in allen beteiligten Kanälen.

## 05.12.2026

- **Neu:** Overlays: Für jeden Overlay-Link wählst du die Leinwandgröße aus einer Liste, zum Beispiel 1920 × 1080 oder Hochformat 1080 × 1920, oder gibst eine eigene Größe ein.
- **Verbessert:** Overlays: Mit mehreren Overlay-Links erscheint jeder Alert nur noch einmal; weitere Links zeigen genau die Alerts, die du ihnen zuordnest.
- **Verbessert:** Kanalpunkte und Alerts: Limits pro Stream und pro Nutzer, eine Rückfrage beim Widerrufen eines Overlay-Links und ein übersichtlicherer Gestalten-Dialog.
- **Verbessert:** „Neu in Botly“ im Kopf öffnet jetzt diese Änderungsliste.
- **Verbessert:** Wenn du in deinem System weniger Bewegung eingestellt hast, verzichtet das Dashboard auf Animationen.
- **Verbessert:** Sicherheit verbessert.
- **Behoben:** YouTube-Commands: Commands, die auf Twitch und YouTube laufen, erscheinen wieder in der Liste.
- **Behoben:** Discord-Tickets: Die Platzhalter für Kategorie und Ticketnummer in der Begrüßung werden jetzt ersetzt.
- **Behoben:** Ist Twitch dein einziger Login, lässt sich Twitch nicht mehr trennen, damit dein Konto erreichbar bleibt.

## 03.12.2026

- **Neu:** Im Alert-Editor siehst du beim Gestalten rechts eine Live-Vorschau, die jeder Änderung sofort folgt.
- **Neu:** Discord-Tickets: Je Kategorie gibt es ein Formular mit bis zu fünf Fragen; die Antworten stehen direkt im Ticket.
- **Neu:** Commands: Mit `{1}` bis `{9}` nutzt du die Wörter nach dem Befehl, z. B. „!hug Bob“.
- **Verbessert:** Alerts als übersichtliche Tabelle, AutoMod-Voreinstellungen, Vorlagen für leere Bereiche und eine feste Speichern-Leiste.
- **Verbessert:** Das Dashboard passt sich an Handy und Tablet an, die kleinste Schrift ist jetzt 12 px.
- **Verbessert:** Sicherheit und Datenschutz verbessert.
- **Behoben:** Der Twitch-Chat verbindet sich nach einer Netzstörung wieder von selbst.

## 28.11.2026

- **Neu:** Im Dialog einer [Kanalpunkte](dashboard/twitch/kanalpunkte.md)-Belohnung testest du jetzt auch den Standard-Alert direkt im Overlay (ab Pro). Der Dialog zeigt dazu, in welchen Overlay-Links Kanalpunkte-Alerts erscheinen.
- **Verbessert:** Eigene Aktion einer Kanalpunkte-Belohnung (Premium): Bild und Text haben je eine eigene Position, und der Text darf bis zu drei Zeilen lang sein.
- **Verbessert:** Nach dem ersten Speichern einer neuen Belohnung bleibt der Dialog offen, Upload und Test stehen sofort bereit. Mit **Speichern und testen** speicherst und testest du in einem Schritt.
- **Behoben:** Das Farbfeld einer neuen Belohnung sah schon gefüllt aus. Jetzt steht dort „automatisch“: Lässt du es leer, wählt Twitch die Farbe.
- **Behoben:** Konten ohne eigenes Profilbild zeigen ein Ersatzbild statt eines kaputten Bildes.

## 27.11.2026

- **Neu:** Eigene Aktion je Kanalpunkte-Belohnung (Premium): Unter **Anzeige im Overlay** wählst du statt des Standard-Alerts eine eigene Aktion mit eigenem Bild, eigenem Ton, Text mit Variablen, Dauer, Lautstärke und Position und testest sie im Overlay.
- **Neu:** **Dank für Geschenk-Abos** (ab Pro): myBotly bedankt sich im Twitch-Chat für verschenkte Abos, mit wechselnden Texten oder deinem eigenen. Die Karte steht unter der Karte **Bot-Konto**; myBotly muss in deinem Kanal aktiv sein.
- **Verbessert:** Variablen unter Textfeldern kannst du überall anklicken, Botly fügt sie an der Stelle des Cursors ein, z. B. bei Commands, Timern, Giveaways, Kanalpunkten, Alerts, Werbung und Event-Nachrichten.
- **Verbessert:** Im Kanalpunkte-Dialog wählst du die Hintergrundfarbe der Belohnung, und Botly zeigt ihr Twitch-Symbol.
- **Verbessert:** Der **Chat-Log** unter Twitch lädt beim Öffnen und beim Kanalwechsel automatisch die neuesten Einträge.
- **Verbessert:** Impressum und Datenschutzerklärung sind aktualisiert (Stand 26. November 2026).
- **Behoben:** Der **Chat-Log** unter YouTube zeigt jetzt Einträge; vorher blieb er leer.
- **Behoben:** In seltenen Fällen antworteten dein Bot oder myBotly in deinem Kanal nicht, und Timer starteten nicht.

## 23.11.2026

- **Neu:** **Event-Nachrichten** unter Twitch (ab Pro): Botly schreibt bei Follow, Sub, Resub, Geschenk-Abos, Cheer, Raid und Kanalpunkten eine Nachricht in den Chat. Jeden Typ schaltest du einzeln ein, mit eigenem Text und Absender, wahlweise als Twitch-Ankündigung. Alle Typen starten ausgeschaltet.
- **Neu:** Commands und Timer senden ihre Antwort wahlweise als **Twitch-Ankündigung** mit Farbe. Fehlt dem gewählten Absender die Berechtigung, sendet dein Streamer-Konto, sonst kommt der Text als normale Nachricht; der Dialog zeigt dir, was gerade gilt.
- **Verbessert:** Der Bereich **Bot-Konto** zeigt, ob der Bot Moderator in deinem Kanal ist. Den Hinweis, den Bot zum Moderator zu machen, siehst du nur noch, wenn er es nicht ist.
- **Verbessert:** Den Hinweis zum Link-Filter im AutoMod kannst du wegklicken.
- **Verbessert:** Die Datenschutzerklärung ist aktualisiert (Stand 23. November 2026).
- **Verbessert:** Sicherheit verbessert.
- **Behoben:** Nach einem Wechsel des Twitch-Kanals zeigt der offene Bereich (z. B. Kanalpunkte, Event-Nachrichten, Auto-Clip, Werbung, Mitspieler) die Daten des neuen Kanals. Vorher blieb der alte Kanal sichtbar.
- **Behoben:** myBotly tritt nach einer Verbindungsunterbrechung keinen Kanälen mehr bei, die myBotly abgewählt haben.

## 22.11.2026

- **Neu:** Die [Willkommensnachricht](dashboard/discord/welcome.md) unter Discord kommt wahlweise im Kanal, als Privatnachricht (PN) oder beides. Bei vielen Beitritten auf einmal schickt Botly höchstens 10 Willkommens-PNs pro Minute und Server.
- **Neu:** Knopf **Bot als Moderator** im Bereich **Bot-Konto** (Twitch, nur für den Kanalinhaber): Er macht den gewählten Bot mit einem Klick zum Moderator in deinem Kanal.
- **Neu:** Fehlt Botly eine Twitch-Berechtigung, zeigt das Dashboard oben den Hinweis, Twitch neu zu verbinden.
- **Verbessert:** Dein Datenexport enthält auch die Versandbelege der E-Mails von Botly sowie deine Kauf- und Einwilligungsnachweise.
- **Verbessert:** Die Datenschutzerklärung ist aktualisiert (Stand 22. November 2026).
- **Behoben:** myBotly verbindet sich sofort, sobald ein Kanal myBotly wählt. Vorher geschah das erst nach einem Neustart von Botly.

## 21.11.2026

- **Neu:** Die Startseite zeigt Bilder aus dem Dashboard. Ein Klick vergrößert sie.
- **Neu:** Hast du mehrere Verträge, wählst du auf der Kündigungsseite aus, welche du kündigst.
- **Neu:** Dein Datenexport enthält das Protokoll deiner Änderungen im Dashboard.
- **Verbessert:** Die Rechtstexte haben je Sprache eine feste Adresse: Deutsch unter `/datenschutz`, `/nutzungsbedingungen` und `/impressum`, Englisch unter `/privacy`, `/terms` und `/legal-notice`.
- **Verbessert:** Discord-Kanäle, die Botly nicht sehen kann, stehen in allen Listen als „Gespeicherter Kanal nicht verfügbar“. Panels, Reaktions-Rollen und Auto-Wipe legst du dort nicht neu an; deine gespeicherten Einstellungen bleiben.
- **Verbessert:** Discord-Editoren können keine Rollen mit gefährlichen Rechten mehr vergeben, z. B. bei Reaction Roles oder der Live-Rolle. Bereits gespeicherte Rollen bleiben.
- **Verbessert:** Der Zahlungsverlauf auf der Abo-Seite zeigt Datum, Betrag und Status in deiner Sprache.
- **Verbessert:** Der Kündigungslink erkennt deine E-Mail-Adresse unabhängig von Groß- und Kleinschreibung.
- **Verbessert:** Die Datenschutzerklärung ist aktualisiert (Stand 21. November 2026).
- **Verbessert:** Sicherheit verbessert.
- **Behoben:** Spielvorschläge unter Discord werden wieder gespeichert.
- **Behoben:** Nach dem Bearbeiten eines Reaction-Role-Panels zeigt die Nachricht den aktuellen Stand, z. B. ein geändertes Emoji.
- **Behoben:** **Panel löschen** löscht nur noch echte Reaction-Panels; bei anderen Nachrichten entfernt es nur die Einträge und ihre Reaktionen.

## 20.11.2026

- **Neu:** Die Startseite zeigt die Preise für Free, Pro und Premium.
- **Neu:** Zähler unter YouTube arbeiten wie unter Twitch, mit Textvorlage und eigener Schrittweite.
- **Verbessert:** Nach einem Tarifwechsel stehen die Funktionen in laufenden Bots sofort bereit. Auch Änderungen an Regulars wirken sofort.
- **Verbessert:** Die Antworten der Mitspieler-Liste im Chat kommen in der Sprache, die du im Dashboard eingestellt hast.
- **Verbessert:** Beim Wechsel der Sprache bleibst du in der Ansicht, die du gerade offen hast. Datumsangaben im Dashboard erscheinen in deiner Sprache.
- **Verbessert:** Giveaway, Counter und Countdown zeigen beim Eingeben, wie viele Zeichen du schon geschrieben hast und wie viele erlaubt sind.
- **Verbessert:** Die Discord-Kanalauswahl zeigt nur Kanäle, die Botly sehen kann. Ein gespeicherter Kanal, den Botly nicht mehr sieht, bleibt als „Gespeicherter Kanal nicht verfügbar“ erhalten.
- **Verbessert:** Die Startseite passt auf Handys, nichts ragt mehr seitlich heraus. Unbekannte Adressen zeigen eine eigene Fehlerseite.
- **Verbessert:** Die leere Einzelseite **Audit Log** ist entfernt. Das Audit-Log unter Discord bleibt.
- **Verbessert:** Abo-Seite und Nutzungsbedingungen nennen einheitlich: Gemäß § 19 UStG wird keine Umsatzsteuer berechnet. Die Nutzungsbedingungen nennen auch die Jahrespreise.
- **Verbessert:** Konten, die nur KI gebucht haben, kündigen jetzt auch direkt im Dashboard und über die Kündigungsseite.
- **Verbessert:** Die Liste der Free-Funktionen auf der Abo-Seite ist genauer, z. B. gibt es Countdowns nur unter Twitch.
- **Verbessert:** Datenschutzerklärung und Nutzungsbedingungen sind aktualisiert (Stand 20. November 2026).
- **Verbessert:** Sicherheit verbessert.
- **Behoben:** Die Kündigung läuft durchgehend in einer Sprache, vom Link in der E-Mail bis zur Bestätigung.
- **Behoben:** Discord: Auto-Wipe lädt die Kanäle des richtigen Servers, das Bearbeiten von Reaction Roles wirkt wieder, und der Titel eines Reaction-Panels bleibt beim Bearbeiten erhalten.

## 17.11.2026

- **Neu:** Bereich **Kanalpunkte** unter Twitch (ab Pro): Belohnungen anlegen, bearbeiten und löschen, je Belohnung Overlay-Alert an oder aus, eigener Alert-Text und optionale Chat-Antwort.
- **Neu:** Overlay-Alerts (Follow, Sub, Raid, Cheer, Kanalpunkte) gibt es jetzt für alle Kanäle mit Pro oder Premium und verbundenem Twitch-Kanal.
- **Neu:** Im Premium-Plan: der [Alert-Editor](dashboard/overlays-alerts.md#alerts-gestalten-alert-editor). Über **Gestalten** stellst du je Alert-Typ Texte mit Variablen, Schrift, Position und Farben ein, lädst ein eigenes Bild und einen eigenen Ton hoch und siehst alles in der Live-Vorschau.
- **Neu:** Zwölf Schriften stehen zur Wahl, darunter Montserrat, Bebas Neue, Press Start 2P und Permanent Marker. Alle liegen auf dem Botly-Server.
- **Verbessert:** **Chat-Log**: Zeiten erscheinen in deiner Zeitzone und Sprache; **Heute** beginnt um Mitternacht bei dir.
- **Verbessert:** **← Zurück** auf Seiten wie Clips, Profil oder Abo führt zurück an die Stelle im Dashboard, von der du gekommen bist.
- **Verbessert:** Verlässt du eine Seite mit ungespeicherten Änderungen, fragt Botly selbst nach (Speichern, Verwerfen, Abbrechen) statt der Warnung des Browsers.
- **Verbessert:** Fehler und Warnungen bleiben sichtbar im Bereich stehen, statt als kurze Meldung zu verschwinden, z. B. bei Commands, Giveaway, Counter, Regulars, Mitspieler, Kanalpunkte, Editoren, Overlays, Alerts, Abo und Discord.
- **Verbessert:** Die [Datenschutzerklärung](https://botly.thymply.de/datenschutz) und die [Nutzungsbedingungen](https://botly.thymply.de/nutzungsbedingungen) beschreiben, wie Botly hochgeladene Bilder und Töne speichert.
- **Behoben:** **Auto-Clip** erstellt wieder Clips. Dafür braucht Botly die Twitch-Berechtigung `clips:edit`: Fehlt sie, zeigt dir der Bereich Auto-Clip den Hinweis **Neu verbinden**, sobald du einen Trigger einschaltest.
- **Behoben:** Der Dialog für Editoren öffnet sich unter YouTube und Discord wieder richtig.

## 16.11.2026

- **Verbessert:** Neu eingerichtete Alert-Typen starten ausgeschaltet. Du schaltest im Bereich **Alerts** (Twitch bzw. YouTube) nur die Typen ein, die du im Stream sehen willst, und speicherst. Hattest du schon einen Overlay-Link, bleiben deine Alerts so eingestellt wie bisher.
- **Verbessert:** Der Bereich **Alerts** zeigt einen Hinweis mit Link zu **Tools** → **Overlays**, wo du den Overlay-Link für OBS erstellst und kopierst.
- **Verbessert:** Der Bereich **Bot-Status** heißt jetzt **Bot-Konto** (Twitch und YouTube). Der Absender **Standard** schreibt so, wie es im Bereich **Bot-Konto** eingestellt ist.
- **Behoben:** Der **Test**-Knopf eines ausgeschalteten Alert-Typs meldet einen Hinweis, statt den Test als gesendet anzuzeigen.

## 13.11.2026

- **Verbessert:** Die Seiten zur eingestellten Desktop App sind entfernt (Installation, Alert-Editor, Custom Alerts, Alert-Kanäle, Action-Chains, Medien, Kanalpunkte, Donations, CrossChat, KI-Assistent; die KI-Einstellungen findest du weiter im Dashboard), ebenso OBS-Steuerung, die Donation-Integration, die Trigger- und Aktions-Referenz und die Beispiele dazu. Alerts laufen über Overlays als Browser-Source im Dashboard.
- **Verbessert:** Die [Feature-Übersicht](erste-schritte/feature-uebersicht.md) ist nach Plattformen sortiert: Plattformübergreifend, Twitch, YouTube, Discord.

## 24.07.2026

- **Verbessert:** Die Botly Desktop App wird eingestellt. An ihre Stelle treten Overlays als Browser-Source im Dashboard, ohne Download.
