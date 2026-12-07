# inventar.

**Inventarverwaltung für Schulen und kleine Organisationen – als Windows-Desktop-App.**

Hardware, Komponenten, Kabel, Adapter und Software an einem Ort erfassen: wo etwas steht, wie viel davon da ist und wer es benutzt. Alles läuft lokal auf deinem PC – ohne Server, ohne Konto, ohne Internet.

[![Neueste Version](https://img.shields.io/github/v/release/Tivi-Dev/inventar.?label=Version)](https://github.com/Tivi-Dev/inventar./releases/latest)
[![Lizenz: MIT](https://img.shields.io/badge/Lizenz-MIT-blue)](LICENSE)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6)

## Download

**[⬇ Inventar-Setup herunterladen](https://github.com/Tivi-Dev/inventar./releases/latest)** (ca. 130 MB, Windows 10/11, 64 Bit)

## Installation

1. Die Datei `Inventar-Setup-….exe` aus dem neuesten Release herunterladen und starten.
2. Windows zeigt eventuell „Der Computer wurde durch Windows geschützt“, weil die App nicht signiert ist: **Weitere Informationen → Trotzdem ausführen**.
3. Im Installer einen Ordner wählen und **Installieren** klicken.
4. Die App über die Desktop-Verknüpfung **Inventar** starten. Beim ersten Start richtet sie ihre Datenbank ein – das dauert einige Sekunden.

Zusätzliche Programme werden nicht gebraucht: Datenbank (MariaDB) und PHP sind in der App enthalten.

## Funktionen

- **Fünf Kategorien:** Hardware, Komponente, Kabel, Adapter und Software
- **Inventargruppen** (z. B. Notebook, Beamer) mit bis zu drei eigenen Zusatzfeldern wie Seriennummer oder Anschluss
- **Einträge** mit Bezeichnung, Bestand und Standort; Bestand 0 bleibt als Datensatz erhalten
- **Standorte** mit Adresse, **Räume** nach Etage und **Arbeitsplätze**
- **Personen** mit eigener Kennung – Geräte lassen sich Personen und Arbeitsplätzen zuordnen
- **Suche, Filter und Sortierung**, Tabellen- oder Kachelansicht, Befehlspalette mit `Strg + K`
- **Kennzahlen** zu Bestand, leeren Einträgen, Gruppen und Standorten
- **Dunkel- und Hellmodus**
- **JSON-Sicherung** des gesamten Datenbestands zum Herunterladen

## Deine Daten

- Alle Daten liegen auf deinem PC unter `%APPDATA%\Inventar`.
- Die Datenbank ist nur auf dem eigenen Rechner erreichbar (`127.0.0.1`) und durch ein zufälliges Passwort geschützt, das bei der Installation entsteht.
- Die App sendet keine Daten ins Internet.
- Beim Deinstallieren bleibt der Datenordner erhalten. Wer alles entfernen möchte, löscht `%APPDATA%\Inventar` von Hand.

## Updates

Neue Versionen erscheinen unter [Releases](https://github.com/Tivi-Dev/inventar./releases). Zum Aktualisieren einfach den neuen Installer ausführen – deine Daten bleiben erhalten und werden beim ersten Start automatisch auf den neuen Stand gebracht.

## Häufige Fragen

**Warum warnt Windows beim Installieren?**
Die App ist nicht mit einem kostenpflichtigen Zertifikat signiert. Die Prüfsumme (SHA-256) jeder Version steht in den Release-Notizen.

**Die App startet nicht – was tun?**
Im Ordner `%APPDATA%\Inventar` liegt `protokoll.txt` mit dem Grund. Häufigste Ursache: Ein anderes Programm belegt den Datenbank-Port 3307.

**Kann ich die App auf mehreren PCs gleichzeitig nutzen?**
Jede Installation hat ihren eigenen Datenbestand. Daten lassen sich über die JSON-Sicherung übertragen.

## Lizenz

[MIT](LICENSE) © 2026 Tivi-Dev

Mitgeliefert und unter eigenen Lizenzen: Electron (MIT), PHP (PHP License), MariaDB (GPLv2, Lizenztexte im Installationsordner unter `resources/mariadb`), Phosphor Icons (MIT), Schrift Manrope (SIL Open Font License).

---

Entstanden als Schulprojekt.
