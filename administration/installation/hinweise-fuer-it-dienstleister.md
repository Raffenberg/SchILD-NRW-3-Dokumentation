---
title: "Programmbausteine und ihr Zusammenspiel"
---

# Programmbausteine und ihr Zusammenspiel

SchILD-NRW 3 ist ein Teil der Schulverwaltungssoftware (SVWS). Anders als bei SchILD-NRW 2 müssen mehrere zusammengehörende Komponenten bereitstehen. Die folgende Übersicht hilft der Schule und der IT bei der Planung.

## Programmbausteine

[![SchILD und die Browseranwendungen greifen im Verwaltungsnetz auf den SVWS-Server zu; der Server greift auf MariaDB zu. DBeaver und WeNoM sind optionale Ergänzungen.](/bilder/installation/svws-programmbausteine.svg)](/bilder/installation/svws-programmbausteine.svg)

*Zusammenspiel bei einer typischen Server-Client-Installation. WeNoM wird getrennt betrieben.*

| Baustein | Funktion und Installation |
| --- | --- |
| **SVWS-Server** | Dienst mit Geschäftslogik, REST-API und Webserver. Liefert den SVWS-Client und den SVWS-AdminClient aus. |
| **MariaDB** | Verwaltet die Schuldatenbanken (Schemata), Benutzerzugänge und Datenbankzugriffe. Der Windows-Installer kann MariaDB mitinstallieren; ein vorhandener geeigneter Datenbankserver kann ebenfalls angebunden werden. |
| **SchILD-NRW 3** | Windows-Programm für die tägliche Schulverwaltung. Greift sowohl über die SVWS-API als auch teilweise direkt auf MariaDB zu. |
| **SVWS-Client** | Browseranwendung unter `https://servername`, u. a. für Schulverwaltungsaufgaben, Laufbahnplanung und Kursblockung. Keine separate Installation an den Arbeitsplätzen nötig. |
| **SVWS-AdminClient** | Browseranwendung unter `https://servername/admin` für Einrichtung, Schema-Verwaltung, Migration und SQLite-Sicherungen. |
| **SVWS-Tools** | Zusätzliche Webanwendungen wie SVWS-Konferenz, SVWS-Prognos und SVWS-WebLuPO. Werden separat entpackt und vom SVWS-Server ausgeliefert; Startseite unter `https://servername/app/start`. |
| **Java-Laufzeit (JDK)** | Wird vom Windows-Installer zusammen mit dem SVWS-Server mitgeliefert und ist an dessen Version gekoppelt. |

### Optionale Ergänzungen

- [DBeaver](https://dbeaver.io/): Werkzeug für die technische Datenbankadministration und Sicherung. Kein Bestandteil von SchILD und für die tägliche Schulverwaltung nicht erforderlich. Änderungen an produktiven Tabellen außerhalb der Anwendungen nur mit der Fachberatung abstimmen.
- [SVWS-WeNoM (WebNotenManager)](https://doku.svws-nrw.de/svws-wenom/): eigenständige Webanwendung zur Online-Notenerfassung durch Lehrkräfte. Synchronisiert Leistungsdaten mit dem SVWS-Server über eine abgesicherte Verbindung. Der SVWS-Server bleibt im geschützten Verwaltungsnetz; WeNoM ist kein direkt öffentlich erreichbarer SVWS-Client.
- [SVWS-GradeHub](https://doku.svws-nrw.de/svws-module/svws-gradehub/): alternative dateibasierte Notenerfassung; siehe auch [Noteneingabe](/zeugnisse/noteneingabe).

## Versionskompatibilität

Prüfen Sie vor der Erstinstallation und vor jedem Update in den [SchILD-NRW-3-Releases](https://github.com/SVWS-NRW/Schild-NRW-3/releases) und [SVWS-Server-Releases](https://github.com/SVWS-NRW/SVWS-Server/releases), welche Versionen zusammenpassen. Lesen Sie auch die [SVWS-Tools-Releases](https://github.com/SVWS-NRW/SVWS-Tools/releases). Die jeweils neuesten Versionen müssen nicht zwangsläufig zusammenpassen. Alle SchILD-Arbeitsplätze müssen eine zum Server passende Version verwenden.

## Speicherorte unter Windows

Die folgenden Angaben sind typische Pfade einer Standardinstallation; tatsächlich gewählte Pfade können abweichen.

| Speicherort | Inhalt und Zugriff |
| --- | --- |
| `C:\Programme\SVWS-Server\db` | MariaDB-Programmdateien |
| `C:\Programme\SVWS-Server\java` | Java-Laufzeit |
| `C:\Programme\SVWS-Server\svws-server` | SVWS-Server-Programm |
| `C:\ProgramData\SVWS-Server\data` | MariaDB-Datenverzeichnis; kein Zugriff für normale Nutzer |
| `C:\ProgramData\SVWS-Server\res\svwsconfig.json` | Konfiguration inkl. technischer Zugangsangaben; schützen |
| `C:\ProgramData\SVWS-Server\logs` | Server-Protokolle |
| `C:\ProgramData\SVWS-Server\client` | Bei entsprechenden Installationen Dateien des SVWS-Clients |
| `Dokumente\SVWS.cer` | Bei der Einrichtung erzeugtes öffentliches Zertifikat |
| `C:\Programme (x86)\SchILD3.0` | Beispiel für SchILD-Programmverzeichnis; Nutzer benötigen Lesezugriff |
| `C:\SVWS-Arbeitsverzeichnis` | Beispiel für gemeinsam verwendete Arbeitsdateien (Reports, Connection-Files, Dokumente, Sicherungen und ggf. tools) |

Auf Server-Programmdateien und Server-Datenverzeichnis erhalten normale SchILD-Anwender keinen Zugriff. Das Arbeitsverzeichnis wird davon getrennt gehalten; siehe [Arbeitsverzeichnis und Restarbeiten](/administration/installation/arbeitsverzeichnis).

## Weitere Grundlagen

<a id="datenbank-und-installation"></a>
<a id="datenbank-schemata"></a>
<a id="die-unterschiedlichen-nutzer"></a>
<a id="nutzer-und-kennwörter"></a>
<a id="mariadb-root"></a>
<a id="schema-admin"></a>
<a id="schild-nutzer-–-administrator"></a>

- [Datenbankschemata und Benutzer](/einstieg/grundlagen/faq): Schemata, technische Zugangsdaten und Benutzerrechte.
- <a id="systemvoraussetzungen"></a>[Systemvoraussetzungen](/administration/installation/systemvoraussetzungen): Ressourcen, Netzwerk und nicht unterstützte Systeme.
- <a id="die-ordnerstruktur"></a>[Ordnerstruktur](/administration/installation/arbeitsverzeichnis): Freigaben, Arbeitsverzeichnis und Einstellungen.
- <a id="installationsübersicht"></a>[Windows-Server und Clients](/administration/installation/installation-svws-server-und-schild-nrw-3): Architektur und Installationsablauf.
- <a id="datenbankstruktur"></a>[Umstieg vorbereiten](/administration/installation/umstieg-vorbereiten): Migration aus SchILD-NRW 2.
- <a id="nicht-unterstützte-systeme"></a>[Weitere Installationsmöglichkeiten](/administration/installation/weitere-installationsmoeglichkeiten).
