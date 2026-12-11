---
title: Bot-Import
description: Commands, Timer und Einstellungen von Nightbot, Fossabot, Moobot, StreamElements oder Streamlabs importieren.
---

# Bot-Import

Du wechselst von einem anderen Bot zu Botly? Kein Problem — importiere deine bestehenden Commands mit wenigen Klicks.

Du findest den Import im Twitch-Dashboard links in der Seitenleiste unter **Einstellungen** → **Import**. Dort gibt es für jede Quelle eine eigene Karte. Auf der Seite **Commands** startet der Knopf **Importieren** einen kürzeren Weg für Nightbot, Moobot, StreamElements und CSV; **Mehr Import-Optionen** führt dich zurück zur Seite **Import**.

## Unterstützte Quellen

| Quelle | Methode | Commands | Timer | Regulars | AutoMod |
|--------|---------|:--------:|:-----:|:--------:|:-------:|
| **Nightbot** | OAuth (automatisch) | ✓ | ✓ | ✓ | ✓ |
| **Fossabot** | Datei-Upload (JSON) | ✓ | — | — | — |
| **Moobot** | Datei-Upload (JSON) | ✓ | — | — | — |
| **StreamElements** | Datei-Upload (CSV) | ✓ | — | — | — |
| **Streamlabs Chatbot** | Datei-Upload (CSV) | ✓ | — | — | — |
| **CSV (manuell)** | Datei-Upload (CSV) | ✓ | — | — | — |

---

## Nightbot

Der Nightbot-Import ist der umfangreichste — er holt automatisch alles über OAuth.

!!! tip "Schritt-für-Schritt-Anleitung"
    [Befehle von Nightbot zu Botly mitnehmen](../../beispiele/befehle-von-nightbot-importieren.md)

### Voraussetzungen

- Du bist bei Nightbot mit dem gleichen Twitch-Account eingeloggt
- Nightbot OAuth ist in Botly konfiguriert (Standard bei botly.thymply.de)

### Schritt für Schritt

1. Öffne **Twitch Bot** und klicke links unter **Einstellungen** auf **Import**
2. Klicke in der Karte **Nightbot** auf **Mit Nightbot verbinden**
3. Du wirst zu Nightbot weitergeleitet — bestätige den Zugriff
4. Zurück in Botly klickst du in der Karte **Nightbot** auf **Import-Vorschau**. Du siehst eine **Vorschau** aller gefundenen Daten:
    - **Commands** mit konvertierten Variablen
    - **Timer** (werden als Auto-Timer-Commands importiert)
    - **Regulars** (deine Stammzuschauer)
    - **Spam Protection** (wird in AutoMod-Einstellungen übernommen)
5. Wähle aus was du importieren möchtest
6. Klicke auf **Ausgewählte importieren**

### Variablen-Konvertierung

Nightbot-Variablen werden automatisch in Botly-Variablen umgewandelt:

| Nightbot | Botly | Beschreibung |
|----------|-------|-------------|
| `$(user)` | `{user}` | Benutzername |
| `$(channel)` | `{channel}` | Kanalname |
| `$(query)` | `{query}` | Text nach dem Command |
| `$(1)` bis `$(9)` | `{1}` bis `{9}` | Einzelnes Wort nach dem Command |
| `$(touser)` | `{touser}` | Erwähnter User oder Absender |
| `$(count)` | `{count}` | Aufruf-Zähler (gesamt) |
| `$(uptime)` | `{uptime}` | Stream-Laufzeit |
| `$(title)` | `{title}` | Stream-Titel |
| `$(game)` | `{game}` | Aktuelle Kategorie |
| `$(followage)` | `{followage}` | Follow-Dauer |
| `$(watchtime)` | `{watchtime}` | Zuschauzeit |
| `$(userlevel)` | `{userlevel}` | Berechtigungsstufe |
| `$(urlfetch URL)` | `{urlfetch:URL}` | URL-Abruf |
| `$(urlfetch json URL)` | `{urlfetch_json:URL}` | JSON-URL-Abruf |
| `$(customapi URL)` | `{urlfetch:URL}` | Custom API Abruf |
| `$(time ZONE)` | `{time:ZONE}` | Uhrzeit |
| `$(countdown DATUM)` | `{countdown:DATUM}` | Countdown |

!!! warning "Nicht unterstützte Variablen"
    `$(eval ...)` (JavaScript-Ausdrücke) wird bei jedem Import **deaktiviert**: Botly führt keinen fremden Code aus. Die Vorschau zeigt dazu je Command einen Hinweis, der Text bleibt unverändert stehen. Das gilt für alle Quellen, auch wenn der Command in der Vorschau angehakt ist.

    Beim Nightbot-Import schaltet die Vorschau außerdem Commands aus, die Variablen für YouTube, Abonnenten-Zahl, Song, aktuellen Song, Follower-Zahl oder Zuschauerzahl oder Vorlagen in doppelten geschweiften Klammern enthalten.

    `$(random ...)` bleibt dagegen aktiv. Die Vorschau warnt nur, dass die Ausgabe von Nightbot abweichen kann.

    Du kannst diese Commands nach dem Import manuell anpassen.

    Variablen, die Botly nicht kennt (zum Beispiel `$(querystring)`), nennt die Vorschau ebenfalls je Command. Sie bleiben als Text im Command stehen.

### Permission-Level Mapping

| Nightbot | Botly |
|----------|-------|
| Owner | Broadcaster |
| Moderator / Supermoderator | Mod |
| Twitch VIP | VIP |
| Subscriber | Subscriber |
| Regular | Regular |
| Everyone | Alle |

---

## Fossabot

### Export aus Fossabot

1. Öffne das **Fossabot Dashboard**
2. Gehe zu **Commands**
3. Klicke auf **Export** → Lade die JSON-Datei herunter

### Import in Botly

1. Öffne **Twitch Bot** und klicke links unter **Einstellungen** auf **Import**
2. Klicke in der Karte **Fossabot** auf **Datei hochladen (JSON)**
3. Wähle die JSON-Datei
4. Prüfe die Vorschau — Variablen werden automatisch konvertiert
5. Klicke auf **Ausgewählte importieren**

!!! info "Unterstützte Variablen"
    Fossabot nutzt die gleiche `$(variable)` Syntax wie Nightbot. Die meisten Variablen werden automatisch konvertiert. Commands mit `$(eval ...)` importiert Botly ausgeschaltet.

---

## Moobot

### Export aus Moobot

1. Öffne das **Moobot Dashboard**
2. Gehe zu **Commands**
3. Exportiere die Commands als JSON-Datei

### Import in Botly

1. Öffne **Twitch Bot** und klicke links unter **Einstellungen** auf **Import**
2. Klicke in der Karte **Moobot** auf **Datei hochladen (JSON)**
3. Wähle die JSON-Datei
4. Prüfe die Vorschau
5. Klicke auf **Ausgewählte importieren**

### Variablen-Konvertierung (Moobot)

Moobot nutzt ein eigenes Format mit Unterstrichen:

| Moobot | Botly |
|--------|-------|
| `_USER_` | `{user}` |
| `_CHANNEL_` | `{channel}` |
| `_QUERY_` | `{query}` |
| `_COUNT_` | `{count}` |
| `_UPTIME_` | `{uptime}` |
| `_GAME_` | `{game}` |
| `_TITLE_` | `{title}` |

!!! warning "Nicht unterstützt"
    `_RANDOM_`, `_GAME_FOR_`, `_SUBCOUNT_`, `_VIEWERS_` werden nicht konvertiert.

---

## StreamElements

### Export aus StreamElements

1. Öffne das **StreamElements Dashboard**
2. Gehe zu **Chat Bot** → **Chat Commands**
3. Exportiere die Commands als CSV-Datei

### Import in Botly

1. Öffne **Twitch Bot** und klicke links unter **Einstellungen** auf **Import**
2. Klicke in der Karte **StreamElements** auf **Datei hochladen (CSV)**
3. Wähle die CSV-Datei
4. Prüfe die Vorschau
5. Klicke auf **Ausgewählte importieren**

StreamElements nutzt die `$(variable)` Syntax — die Konvertierung funktioniert wie bei Nightbot.

---

## Streamlabs Chatbot

### Export aus Streamlabs

1. Öffne den **Streamlabs Chatbot**
2. Gehe zu **Commands**
3. Exportiere als CSV-Datei

### Import in Botly

1. Öffne **Twitch Bot** und klicke links unter **Einstellungen** auf **Import**
2. Klicke in der Karte **Streamlabs Cloudbot** auf **Datei hochladen (CSV)**
3. Wähle die CSV-Datei
4. Prüfe die Vorschau
5. Klicke auf **Ausgewählte importieren**

Streamlabs-spezifische Variablen wie `{user.name}` werden automatisch zu `{user}` konvertiert.

---

## Manueller CSV-Import

Du kannst Commands auch aus einer eigenen CSV-Datei importieren.

Öffne dazu **Twitch Bot** → **Import** und klicke in der Karte **Universaler CSV/TSV Import** auf **Datei hochladen**.

### CSV-Format

- **Encoding:** UTF-8 (mit oder ohne BOM)
- **Trennzeichen:** Semikolon `;`, Tab oder Komma `,` (wird automatisch erkannt)
- **Maximale Dateigröße:** 2 MB

### Spalten

| Spalte | Alternativen | Pflicht | Beschreibung |
|--------|-------------|:-------:|-------------|
| `command` | `cmd`, `name`, `command_name`, `trigger` | ✓ | Command-Name mit `!` |
| `response` | `message`, `output`, `reply`, `text` | ✓ | Bot-Antwort |
| `cooldown` | `cd` | — | Cooldown in Sekunden (Standard: 5) |
| `userlevel` | `user_level`, `level`, `permission`, `access` | — | Berechtigungsstufe (Standard: everyone) |

### Beispiel

```csv
command;response;cooldown;userlevel
!social;Folge mir auf Twitter: @meinkanal;30;everyone
!discord;Unser Discord: discord.gg/mein-server;10;everyone
!so;Schaut mal bei {touser} vorbei! https://twitch.tv/{touser};5;mod
```

### Beispieldateien herunterladen

Lade diese Vorlagen herunter und passe sie an:

- [commands_beispiel.csv](../../downloads/commands_beispiel.csv) — 5 Beispiel-Commands
- [timer_beispiel.csv](../../downloads/timer_beispiel.csv) — 3 Beispiel-Timer
- [regulars_beispiel.csv](../../downloads/regulars_beispiel.csv) — 5 Beispiel-Regulars

---

## Nach dem Import

- Importierte Commands sind sofort aktiv (außer solche mit `$(eval ...)` und, beim Nightbot-Import, mit den oben genannten nicht übernehmbaren Variablen)
- Prüfe die importierten Commands unter **Custom Commands**
- Deaktivierte Commands haben einen Hinweis warum sie deaktiviert wurden
- Du kannst alle importierten Commands nachträglich bearbeiten
- Im **Import-Verlauf** siehst du eine Übersicht aller durchgeführten Importe

!!! tip "Duplikate"
    Wenn ein Command mit dem gleichen Namen bereits existiert, wird er beim Import **übersprungen** und nicht überschrieben. Du siehst in der Vorschau welche Commands übersprungen werden.
