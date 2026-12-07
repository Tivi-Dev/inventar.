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
- **Unterkategorien:** Hardware ist gegliedert in PC, Server, Drucker, Netzwerkgerät, Peripherie und Mobile Endgeräte – mit vorbelegten Gerätearten wie Desktop-PC, Switch oder Smartphone. Eigene Unterkategorien lassen sich jederzeit anlegen.
- **Merkmale:** passende Eigenschaften je Geräteart, z. B. Prozessor, Arbeitsspeicher oder Anschlüsse – als Auswahlliste, Zahl mit Einheit oder Text
- **Einträge** mit Bezeichnung, Modell, Bestand, Standort und bis zu drei eigenen Zusatzfeldern wie Seriennummer
- **Standorte** mit Adresse, **Räume** nach Etage und **Arbeitsplätze**
- **Personen** mit eigener Kennung – Geräte lassen sich Personen und Arbeitsplätzen zuordnen
- **Netzwerk:** Verbindungen zwischen Geräten, Komponenten, Kabeln, Adaptern und Software als Grafik
- **Suche, Filter und Tab-Leisten**, Tabellen- oder Kachelansicht, Befehlspalette mit `Strg + K`
- **Automatisches Speichern** jeder Änderung
- **Export** als JSON (Sicherung) und CSV (z. B. für Excel)
- **Dunkel- und Hellmodus**, Option „Bewegung reduzieren“

## Deine Daten

- Alle Daten liegen auf deinem PC unter `%APPDATA%\Inventar`.
- Die Datenbank ist nur auf dem eigenen Rechner erreichbar (`127.0.0.1`) und durch ein zufälliges Passwort geschützt, das bei der Installation entsteht.
- Die App sendet keine Daten ins Internet. Sie fragt nur bei GitHub nach, ob es eine neue Version gibt.
- Beim Deinstallieren bleibt der Datenordner erhalten. Wer alles entfernen möchte, löscht `%APPDATA%\Inventar` von Hand.

## Updates

Ab Version 1.1.0 aktualisiert sich die App **automatisch**: Sie sucht beim Start und alle 6 Stunden nach einer neuen Version, lädt sie im Hintergrund und fragt dann „Jetzt neu starten“ oder „Später“. Deine Daten bleiben dabei erhalten.

**Von Version 1.0.0:** 1.0.0 kann sich noch nicht selbst aktualisieren. Einmal den [neuesten Installer](https://github.com/Tivi-Dev/inventar./releases/latest) herunterladen und ausführen – danach kommen Updates von selbst.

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
