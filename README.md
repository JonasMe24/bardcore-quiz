# Bardcore Quiz – Anleitung

## Online stellen (einmalig)
Die App ist eine einzige Datei: `index.html`. Sie muss unter einer **https-Adresse** liegen (YouTube spielt nicht aus einer lokalen Datei).
Einfachster Weg, kostenlos: GitHub Pages
1. Auf GitHub ein **öffentliches** Repository anlegen (z.B. `bardcore-quiz`) und `index.html` hochladen.
2. Settings → Pages → Branch `main` / root → Save.
3. Nach ~1 Minute läuft die App unter `https://<dein-name>.github.io/bardcore-quiz/`.

Ein eigener Server ist nicht nötig. Die Handys reden über einen öffentlichen MQTT-Broker (HiveMQ) miteinander. Alle brauchen nur mobiles Internet.

## Spielen
1. **Musik-Handy** öffnet die Seite → „Neues Spiel erstellen“.
2. Songliste eintragen, eine Zeile pro Song:
   `YouTube-Link | Titel | Interpret | Album`
   - Album darf leer bleiben (dann wird nur Titel + Interpret gefragt).
   - Mehrere richtige Antworten mit `;` trennen, z.B. `Bad Romance; Bad Romans`.
   - Startzeit über den Link: `...watch?v=XXXX&t=45`.
   - Die Liste wird auf dem Handy gespeichert.
3. Alle anderen scannen den QR-Code (oder geben den 5-stelligen Raum-Code ein) und melden sich mit ihrem Namen an (max. 20).
4. „Erster Song“ → das Video läuft verdeckt, die Zeit läuft.
5. Spieler schicken Titel, Interpret und Album **einzeln** ab. Abgeschickt ist abgeschickt.
6. „Auflösen“ → Lösung, wer was richtig hatte, Zeiten, ⚡ für den Schnellsten pro Feld, Punktestand.
   Tippfehler werden toleriert. Der Host kann jede Antwort per Tippen auf richtig/falsch umstellen.

## Punkte (einstellbar)
- 1 Punkt pro richtigem Feld
- +1 Bonus für den/die Schnellste/n mit richtiger Antwort pro Feld

## Gut zu wissen
- Lädt ein Handy neu (auch das Musik-Handy), geht's einfach weiter.
- Manche YouTube-Videos erlauben kein Einbetten → „In YouTube öffnen“ oder „Song überspringen“.
- iPhone: Startet der Song nicht von selbst, einmal direkt aufs Video tippen.
- Vor dem Festival einmal mit 2–3 Handys testen.
