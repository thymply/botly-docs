---
title: AutoMod für Twitch und YouTube einrichten
description: Schritt für Schritt den AutoMod für deinen Twitch- und YouTube-Chat einrichten. Botly löscht Spam, Links, Caps-Lock und gesperrte Begriffe automatisch.
---

# AutoMod für Twitch und YouTube einrichten

**Ziel:** Botly hält deinen Chat sauber und löscht Spam, fremde Links, Caps-Lock und gesperrte Begriffe automatisch oder gibt einen Timeout.

## Voraussetzungen

- Ein Botly-Konto. In **Free** gibt es **Caps-Filter**, **Spam-Filter**, **Link-Filter** und **Gesperrte Begriffe**.
- Ab **Pro** kommen **Emote-Filter**, **Duplikat-Filter**, **Zeichen-Wiederholung** und **Symbol-Filter** dazu.
- Dein Twitch-Kanal ist mit Botly verbunden ([Erster Bot](../erste-schritte/erster-bot.md)).
- Für den YouTube-Chat brauchst du **Pro** oder **Premium**. Der AutoMod läuft dort im YouTube-Chat-Bot, und den gibt es erst ab Pro.

## Schritt für Schritt

### 1. Voreinstellung wählen

1. Öffne **Twitch Bot** und klicke links auf **AutoMod**.
2. Klicke oben unter **Voreinstellung** auf **Locker**, **Standard** oder **Streng**.
3. Botly füllt die Felder aller Filter mit passenden Werten. Gespeichert ist noch nichts.

Hast du schon Felder geändert, fragt Botly vorher nach. Bestätige mit **Übernehmen**.

### 2. Filter anpassen

Jeder Filter ist eine eigene Karte mit einem Schalter oben rechts.

1. Schalte die Filter ein, die du brauchst.
2. Stelle die Grenzwerte ein, z. B. **Max. Großbuchstaben** beim Caps-Filter.
3. Wähle unter **Aktion**, was passiert: **Löschen**, **30s**, **5m** oder **10m** Timeout.
4. Wähle unter **Ausnahme ab**, wer nicht gefiltert wird: **Alle** (der Filter gilt für alle), **Sub**, **Regular**, **VIP** oder **Mod**.
5. Optional: Mit **Lautlos-Modus** greift Botly ohne Hinweis im Chat ein. Unter **Eigene Warnung** schreibst du einen eigenen Hinweistext.

### 3. Links und Begriffe

1. Klicke im **Link-Filter** unter **Whitelist** auf **+ Domain**. Trage erlaubte Seiten ein, eine pro Zeile, z. B. `youtube.com`.
2. Lass **!permit** eingeschaltet, wenn Moderatoren einzelnen Zuschauern kurz Links erlauben sollen. Daneben stellst du die Dauer in Sekunden ein.
3. Klicke in **Gesperrte Begriffe** auf **+ Hinzufügen**. Trage die Begriffe ein, einen pro Zeile.

### 4. Speichern

1. Klicke unten auf **Speichern**.
2. Ab jetzt prüft Botly jede Nachricht in deinem Twitch-Chat.

### 5. YouTube-Chat (ab Pro)

Im YouTube-Chat filtert Botly nur, wenn der YouTube-Chat-Bot läuft. Den gibt es ab **Pro**.

1. Öffne **YouTube Bot** und klicke links auf **AutoMod**.
2. Klicke auf **Von Twitch kopieren**, um deine Twitch-Einstellungen zu übernehmen. Oder richte die Filter wie oben ein.
3. Klicke auf **Speichern**.

## Häufige Fehler

| Problem | Lösung |
|---------|--------|
| Deine Testnachricht wird nicht gelöscht | Botly filtert dich selbst nie. Im Twitch-Chat gilt das auch für deine Moderatoren und Regulars. Teste mit einem normalen Zuschauer-Konto. |
| Ein Filter tut nichts | Prüfe den Schalter der Karte und klicke auf **Speichern**. Die Voreinstellung allein speichert nicht. |
| Eine Karte ist gesperrt | Emote-Filter, Duplikat-Filter, Zeichen-Wiederholung und Symbol-Filter gibt es ab Pro. |
| `!permit` wirkt nicht | `!permit` ist ein Standard-Befehl. Schalte ihn unter **Commands** im Reiter **Default** ein. |
| Twitch blockiert Links trotz `!permit` | Twitch hat einen eigenen Link-Filter. Botly zeigt dazu im Link-Filter den Hinweis **Twitch AutoMod Konflikt** mit einem Link zu den Twitch-Einstellungen. |

## Mehr dazu

- Alle Filter und Standardwerte im Twitch-Chat: [AutoMod (Twitch)](../dashboard/twitch/automod.md)
- YouTube-Chat: [AutoMod (YouTube)](../dashboard/youtube/automod.md)
- Für deinen Discord-Server: [AutoMod (Discord)](../dashboard/discord/automod.md)
