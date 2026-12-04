# Bass Setlists

Offline-App fürs iPad: Bass-Cheatsheets (PDF, HTML, TXT) lesen und Setlists bauen.
Alles wird auf dem Gerät gespeichert (IndexedDB) und läuft nach der Installation ohne Internet.

## Installieren (einmalig mit Internet)
1. Die Seite in Safari auf dem iPad öffnen.
2. Teilen-Symbol → „Zum Home-Bildschirm“.
3. Die App einmal vom Home-Bildschirm starten, damit sie sich vollständig speichert.
Danach funktioniert sie im Flugmodus.

## Bedienung
- Cheatsheets importieren: PDF, HTML oder TXT aus der Dateien-App.
- Setlists: Songs hinzufügen, mit ▲▼ sortieren, „Setlist spielen“.
- Beim Spielen: wischen, an den Rand tippen oder Bluetooth-Fußpedal (Pfeil/Bild-Tasten).
- „Sicherung speichern“ legt eine JSON-Datei mit allem an, „Sicherung laden“ spielt sie zurück.

## Updates
Nach einer Änderung `VERSION` in `sw.js` hochzählen. Das iPad lädt die neue Version, sobald es online ist.

Enthält pdf.js (Apache-2.0), pdf-lib (MIT), Barlow Condensed und JetBrains Mono (SIL OFL), siehe Lizenzdateien.
