# KOM-Jäger

Strava-Segmente in deiner Nähe auf der Karte, Filter für Steigung und Länge, Wind und 3-Tage-Prognose (Open-Meteo) und eine Schätzung, ob du den KOM mit deiner Leistung holen kannst.

Eine einzige statische `index.html`, läuft auf GitHub Pages. Strava Client ID und Secret werden nur im Browser (localStorage) gespeichert.

## Einrichtung
1. Auf https://www.strava.com/settings/api eine App anlegen.
2. Authorization Callback Domain: die Domain der Seite (z.B. `<name>.github.io`).
3. In der Seite unter „Einstellungen“ Client ID und Secret eintragen, dann „Mit Strava verbinden“.

## Modell
Benötigte Leistung für die KOM-Zeit aus Schwerkraft, Rollwiderstand und Luftwiderstand (mit Wind je Abschnitt der Segmentlinie). Verfügbare Leistung über die Dauer: 0,96 × FTP + W′/Dauer.
