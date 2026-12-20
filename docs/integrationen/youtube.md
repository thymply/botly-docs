---
title: YouTube
description: YouTube API Integration, PubSubHubbub und automatische Live-Erkennung.
---

# YouTube Integration

Wie Botly YouTube-Livestreams erkennt, die API nutzt und Quota-sparend arbeitet.

## Verbindung

Botly nutzt **Google OAuth 2.0** für die YouTube-Verbindung. Du autorisierst Botly bei der Anmeldung. Setze auf der Google-Seite das Häkchen beim Zugriff auf YouTube. Ohne das Häkchen wird YouTube nicht verbunden, eine bestehende Verbindung bleibt.

## Live-Erkennung

Botly erkennt YouTube-Livestreams über **PubSubHubbub** (WebSub):

1. YouTube sendet eine Push-Benachrichtigung wenn ein neues Video/Stream startet
2. Botly prüft per API ob es ein Livestream ist
3. Während des Streams: Offline-Check alle 10 Minuten

!!! info "Push statt Dauerabfrage"
    Neue Streams meldet YouTube per Push-Benachrichtigung. Das ist kostenlos und verbraucht kein API-Budget.

## API Quota

Die YouTube Data API hat ein Tagesbudget. Botly geht sparsam damit um.
