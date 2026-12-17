# Montagsmaler – Klassenedition

Eigenständiges, werbefreies Multiplayer-Zeichenspiel für den Unterricht. Keine Registrierung, keine Werbenetzwerke, keine Datenbank. Für bis zu 25 Teilnehmende pro Raum.

## Lokal starten
1. Node.js 20 oder neuer installieren.
2. Im Projektordner `npm install` ausführen.
3. Mit `npm start` starten.
4. Auf dem Host-Rechner `http://localhost:3000` öffnen.
5. Andere Geräte im selben Netzwerk öffnen `http://HOST-IP:3000` (IP des Host-Rechners einsetzen). Die Firewall muss Port 3000 erlauben.

## Online bereitstellen
Einen Node.js-Hosting-Dienst mit WebSocket-Unterstützung wählen, Projekt hochladen, Build-Befehl `npm install` und Startbefehl `npm start` einstellen. Der Dienst muss `PORT` als Umgebungsvariable unterstützen. HTTPS nutzen. Kostenloses Hosting kann schlafen oder Limits haben. Nicht für sensible Personendaten verwenden.

## Bedienung
Lehrperson erstellt Raum und gibt Code weiter. Schülerinnen und Schüler treten mit Namen und Code bei. Die Lehrperson wählt Zeit, Runden und optional eigene Begriffe und startet. Der Zeichner erhält das geheime Wort; die anderen raten im Chat. Richtige Antworten werden nicht als Wort im Chat veröffentlicht.

## Hinweise
- Daten liegen nur im Arbeitsspeicher des Servers; bei Serverneustart gehen Räume verloren.
- Keine dauerhafte Anmeldung, keine Wiederherstellung bei Verbindungsabbruch.
- Raumcodes sind keine starken Zugangspasswörter. Für schulische Nutzung am besten innerhalb eines geschützten Schulnetzwerks oder mit zusätzlicher Zugangssicherung hosten.
- Beim Online-Hosting verarbeitet der Hosting-Anbieter technisch IP-Adressen und Verbindungsdaten. Schulische Datenschutzvorgaben vor Einsatz prüfen; Pseudonyme verwenden.
- Für grosse Klassen vorab im eigenen Netzwerk testen.
