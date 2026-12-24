---
title: Sound-Befehle
description: Zuschauer spielen mit einem Befehl im Twitch- oder YouTube-Chat einen Ton in deinem Stream ab.
---

# Sound-Befehle

Mit einem Sound-Befehl löst ein Zuschauer im Chat einen Ton aus, der einmal in deinem Stream läuft. Das geht im Twitch- und im YouTube-Chat. Botly antwortet dabei nicht im Chat.

!!! info "Ab Pro"
    Sound-Befehle brauchen Pro oder Premium. Wechselst du zu Free, bleiben deine Befehle und Töne gespeichert, spielen aber nicht mehr.

## Vorbereiten

Die Töne laufen über den OBS-Link deiner Alert-Box mit der Markierung **Standard**. Hast du noch keinen, lege ihn unter **Alerts** an und füge ihn in OBS als Browser-Quelle ein.

## Sound-Befehl anlegen

1. Öffne **Sound-Befehle** in der Seitenleiste von Twitch oder YouTube
2. Klicke auf **Neuer Sound-Befehl**
3. Gib den Chat-Befehl ein, zum Beispiel `!tada`. Ohne Vorzeichen setzt Botly ein `!` davor
4. Wähle einen Ton aus und speichere
5. Klicke auf **Im Overlay testen**. Der Ton muss jetzt in OBS zu hören sein

!!! warning "Rechte an Tönen"
    Lade nur Töne hoch, die du verwenden darfst.

## Einstellungen

| Einstellung | Standard | Möglich |
|-------------|----------|---------|
| **Ton** | – | MP3, OGG oder WAV, höchstens 2 MB |
| **Wer darf ihn nutzen?** | Alle | Alle Stufen wie bei Commands |
| **Wartezeit in Sekunden** | 30 | 0 bis 3600, für alle Zuschauer zusammen |
| **Lautstärke** | 70 % | 0 bis 100 % |
| Plattform | Beide | Twitch, YouTube oder beide |

Du kannst bis zu 50 Sound-Befehle anlegen. Pro Minute laufen höchstens 30 Töne.

## Häufige Fragen

??? question "Warum höre ich nichts?"
    Prüfe in OBS, ob der Link der Alert-Box mit der Markierung **Standard** geöffnet ist. Nur über sie laufen die Töne. Klicke danach auf **Im Overlay testen**.

??? question "Können Editoren Sound-Befehle verwalten?"
    Ja, mit dem Recht für Commands. Den OBS-Link legt nur der Kanal-Inhaber an.
