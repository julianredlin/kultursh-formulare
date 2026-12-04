



# Kulturvermittlung SH – Abrechnungs- und Prüfwerkzeuge

Das Portal unterstützt Kulturvermittlerinnen und Kulturvermittler in Schleswig-Holstein dabei, Fahrtkosten und Honorare im Browser zu erfassen und als PDF auszugeben. Für Kulturschulen gibt es einen vereinfachten Verwendungsnachweis, für die Projektkoordination ein separates Prüf- und Signier-Tool. Der Projektstand dient der fachlichen Prüfung durch das Bildungsministerium (MBWFK Schleswig-Holstein). Bitte verwenden Sie dafür ausschließlich Testdaten.

## Funktions-Walkthrough (Video)
https://github.com/user-attachments/assets/0247d6bc-cd1b-4e63-94d4-ebadd45dee64
<!-- HIER_SD_VIDEO_PER_DRAG_AND_DROP_EINBETTEN: KulturSH-Tools Demo-Video Fahrtkosten SD.mp4 -->

> [!NOTE]
> Nach Veröffentlichung steht die hochauflösende Fassung als Dateianhang unter **GitHub Releases** bereit: [Full-HD-Fassung herunterladen (KulturSH-Tools Demo-Video Fahrtkosten HD.mp4)](../../releases/latest).

Der Walkthrough zeigt anhand eines Beispiels den Ablauf von der Fahrtkostenerfassung über den PDF-Export bis zur sachlichen Prüfung im internen Werkzeug.

## Hauptfunktionen im Überblick

| Werkzeug | Funktionsumfang | Version |
| --- | --- | --- |
| [Fahrtkostenerfassung](fahrtkosten.html) | Pkw- und ÖPNV-Fahrten erfassen, Kilometer manuell eingeben oder nach Freigabe online berechnen, Belegbilder lokal hinzufügen und die unterschriebene Abrechnung als PDF herunterladen. Eine geführte Anleitung und ein Musterfall sind enthalten. | 1.12.3 |
| [Honorarerfassung](honorar.html) | Unterrichts- und Projektstunden dokumentieren, das Honorar anhand des hinterlegten Stundensatzes berechnen und den Abrechnungsbogen als PDF speichern. Eine Unterschrift kann im Browser gezeichnet oder als Bild eingefügt werden. | 1.6.3 |
| [Verwendungsnachweis](verwendungsnachweis.html) | Bewilligungsdaten, Einnahmen und Ausgaben erfassen, Summen und Vollständigkeit prüfen sowie den Nachweis als PDF ausgeben. Zwischenstände sind als JSON-Datei speicher- und wieder ladbar. | 1.2.3 |
| Internes Prüf- und Signier-Tool | PDFs lokal öffnen und prüfen, bei Fahrtkosten optional Entfernungen plausibilisieren und Ort, Datum sowie die Unterschrift für den sachlichen und/oder rechnerischen Prüfvermerk in das PDF einfügen. | 3.7.3 |

**Portalversion: 1.4.3.** Die Werkzeugversionen entsprechen dem Quellcode und dem Änderungsprotokoll. Die Fußzeilen von Fahrtkosten, Honorar und Prüf-Tool zeigen noch den jeweils vorherigen Stand.

## Datenschutz & Technik

**Sensible Stammdaten, Bankverbindungen, Belege und Unterschriften werden ausschließlich lokal im Browser verarbeitet.** Die Anwendung lädt diese Daten und die erzeugten oder geöffneten PDFs nicht auf externe Server hoch. Ein PDF-Download ist keine automatische Einreichung. Die Anwendung benötigt kein Backend; die verwendeten Programmbibliotheken werden zusammen mit den Anwendungsdateien bereitgestellt.

- **Lokale Speicherung:** Bei Fahrtkosten und Honorar können Name, Anschrift und E-Mail auf Wunsch im Browser gespeichert werden. Bankverbindungen und Unterschriften speichert die Anwendung nicht dauerhaft im Browser; sie können jedoch im exportierten PDF enthalten sein. Der Verwendungsnachweis speichert seinen Entwurf automatisch lokal, ohne Unterschrift.
- **Freiwillige Online-Funktionen:** Bei aktivierter Routenberechnung oder bestätigter Entfernungsprüfung gehen die verwendeten Ortsangaben an Nominatim und die Routenkoordinaten an OSRM. Beim Öffnen der Karte werden Kartenkacheln von OpenStreetMap geladen. Ein bewusst angeklickter Google-Maps-Link im Prüf-Tool übermittelt die Route an Google. Verwenden Sie für diese Funktionen keine personenbezogenen oder vertraulichen Adressen. Kilometer können Sie auch ohne Onlinedienste erfassen.
- **Interner Zugriff:** Das Prüf-Tool ist für berechtigte Mitarbeitende der Projektkoordination vorgesehen und im öffentlichen Portal nicht verlinkt. Bei einer Online-Bereitstellung muss der interne Bereich serverseitig geschützt werden; die getrennte Navigation allein reicht nicht aus.

## Nutzung & Live-Demo

- **Lokal öffnen:** Öffnen Sie `index.html` aus dem vollständigen Projektordner im Browser. Für einen vollständigen Funktionstest einschließlich PDF-Import im Prüf-Tool starten Sie im Projektordner einen lokalen Webserver mit `python3 -m http.server 8080 --bind 127.0.0.1`. Öffnen Sie anschließend `http://127.0.0.1:8080/` für das Portal bzw. `/intern.html` auf demselben lokalen Server für die interne Werkzeugübersicht.
- **Online ausprobieren:** Die [Online-Demo des öffentlichen Portals](https://redlin.de/kultursh/) bietet die drei öffentlichen Formulare. Für die Bereitstellung auf dem vorgesehenen Zielhost gelten die [Hosting-Hinweise](HOSTING_HINWEISE.md).
- **Änderungen nachvollziehen:** Das [Änderungsprotokoll der Anwendung](changelog.html) ist im Portal verlinkt. Im Repository steht es auch [als Markdown-Datei](CHANGELOG.md) zur Verfügung.
