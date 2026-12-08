<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="bilder/logo-inventar-weiss.png">
    <img src="bilder/logo-inventar.png" alt="inventar." width="320">
  </picture>
</h1>

**Inventarverwaltung für Schulen und kleine Organisationen – als Windows-Desktop-App.**

Hardware, Komponenten, Kabel, Adapter und Software an einem Ort erfassen: wo etwas steht, wie viel davon da ist und wer es benutzt. Alles läuft lokal auf deinem PC – ohne Server, ohne Konto, ohne Internet.

[![Neueste Version](https://img.shields.io/github/v/release/Tivi-Dev/inventar.?label=Version)](https://github.com/Tivi-Dev/inventar./releases/latest)
[![Lizenz: MIT](https://img.shields.io/badge/Lizenz-MIT-blue)](LICENSE)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6)

## Download

**[⬇ Inventar-Setup herunterladen](https://github.com/Tivi-Dev/inventar./releases/latest)** (ca. 135 MB, Windows 10/11, 64 Bit)

## Installation

1. Die Datei `Inventar-Setup-….exe` aus dem neuesten Release herunterladen und starten.
2. Windows zeigt eventuell „Der Computer wurde durch Windows geschützt“, weil die App nicht signiert ist: **Weitere Informationen → Trotzdem ausführen**.
3. Im Installer einen Ordner wählen und **Installieren** klicken.
4. Die App über die Desktop-Verknüpfung **Inventar** starten. Beim ersten Start richtet sie ihre Datenbank ein – das dauert einige Sekunden.

Zusätzliche Programme werden nicht gebraucht: Datenbank (MariaDB) und PHP sind in der App enthalten.

## Funktionen

- **Fünf Kategorien:** Hardware, Komponente, Kabel, Adapter und Software
- **Unterkategorien:** Hardware ist gegliedert in PC, Server, Drucker, Netzwerkgerät, Peripherie und Mobile Endgeräte – mit vorbelegten Gerätearten wie Desktop-PC, Switch oder Smartphone. Eigene Unterkategorien lassen sich jederzeit anlegen.
- **Symbol und Farbe je Geräteart:** über 130 Symbole zur Auswahl, z. B. Laptop, Router, Beamer oder Kamera
- **Merkmale:** passende Eigenschaften je Geräteart, z. B. Prozessor, Arbeitsspeicher oder Anschlüsse – als Auswahlliste, Zahl mit Einheit oder Text. Merkmale einer Unterkategorie gelten automatisch für alle Gerätearten darin.
- **Einträge** mit Bezeichnung, Modell, Bestand, Standort und bis zu drei eigenen Zusatzfeldern wie Seriennummer. Das Formular ist in die Reiter „Allgemein“ und „Merkmale“ geteilt; Einträge lassen sich in eine andere Geräteart verschieben.
- **Standorte** mit optionaler Adresse (Straße, Hausnummer, PLZ, Ort), **Räume** mit optionaler Etage und **Arbeitsplätze**
- **Personen** mit eigener Kennung oder automatisch vergebener ID (`P-001`, `P-002` …) – Geräte lassen sich Personen und Arbeitsplätzen zuordnen
- **Netzwerkkarte:** Verbindungen zwischen Geräten, Komponenten, Kabeln, Adaptern und Software als Grafik – mit Gerätesymbolen, farbigen Kabelarten (LAN, HDMI, USB, Strom …), Ecken an Linien und verschiebbaren Beschriftungen. Bei mehreren gleichen Teilen (z. B. 5 HDMI-Kabel) wird jedes Stück einzeln verbunden.
- **Übersicht** mit Kennzahlen und Bestand nach Kategorie
- **Suche, Filter und Tab-Leisten**, Tabellen- oder Kachelansicht, Befehlspalette mit `Strg + K`
- **Automatisches Speichern** jeder Änderung
- **Export** als JSON (Sicherung) und CSV (z. B. für Excel), **Import** einer JSON-Sicherung (hinzufügen oder ganzen Bestand ersetzen)
- **Dunkel- und Hellmodus**, Option „Bewegung reduzieren“

### In Vorbereitung (nächste Version)

- Übersichtlichere Verwaltung der Gerätearten als Baum und Einstellungen mit Menü links
- **Automatische Sicherung** täglich, an gewählten Wochentagen, wöchentlich oder monatlich in einen frei wählbaren Ordner
- **Updates** in den Einstellungen: Status, „Jetzt prüfen“, automatische Suche abschaltbar
- **Mindestbestand** mit Hinweis „Knapp“, Vorgaben für neue Einträge
- Mehr Darstellung: Design nach System, Akzentfarbe, Schriftgröße, kompakte Ansicht, Startseite
- Werkzeugleiste auf der Netzwerkkarte (Knicke setzen, Beschriftungen fixieren, Legende ein/aus, Raster)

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
Jede Installation hat ihren eigenen Datenbestand. Daten lassen sich über die JSON-Sicherung übertragen: auf dem einen PC exportieren, auf dem anderen unter Import einlesen.

**Wie sichere ich meine Daten?**
Regelmäßig unter Einstellungen → Export die JSON-Sicherung herunterladen. Vor dem Ersetzen des Bestands per Import legt die App selbst eine Sicherung an.

## Lizenz

[MIT](LICENSE) © 2026 Tivi-Dev

Mitgeliefert und unter eigenen Lizenzen: Electron (MIT), PHP (PHP License), MariaDB (GPLv2, Lizenztexte im Installationsordner unter `resources/mariadb`), Phosphor Icons (MIT), Schrift Manrope (SIL Open Font License).

---

Entstanden als Schulprojekt.
