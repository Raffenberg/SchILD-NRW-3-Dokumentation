---
title: "SVWS-Server und SchILD-NRW 3 auf einem Einzelplatz installieren"
---

# SVWS-Server und SchILD-NRW 3 auf einem Einzelplatz installieren

Bei einer Einzelplatzinstallation laufen SVWS-Server, MariaDB und SchILD-NRW 3 auf einem Windows-Arbeitsplatz. Diese Variante eignet sich insbesondere zum Kennenlernen und Testen. Für den produktiven Mehrbenutzerbetrieb empfiehlt sich in der Regel [Windows-Server und Clients](/administration/installation/installation-svws-server-und-schild-nrw-3).

## 1. Vorbereitung

- [Systemvoraussetzungen](/administration/installation/systemvoraussetzungen) prüfen; Windows-Administrationsrechte werden benötigt.
- Kompatible Versionen über die [offiziellen Releases](/administration/installation/wichtige-links) beziehen.
- Bei Übernahme vorhandener SchILD-2-Daten den [Datenbestand vorbereiten und sichern](/administration/installation/umstieg-vorbereiten).

## 2. Server und MariaDB installieren

1. Starten Sie den Windows-Installer `win64-installer-x.y.z.exe` mit administrativen Rechten und akzeptieren Sie die Lizenzvereinbarung.
2. Übernehmen Sie für einen typischen Einzelplatz die vorgeschlagenen Installations- und Datenverzeichnisse.
3. Lassen Sie MariaDB und SVWS-Server mit der vorgesehenen Java-Laufzeit installieren. Verwenden Sie bei einer Migration bevorzugt den AdminClient nach der Installation: Die Optionen **Erstelle ein neues Schema** und **Migriere aus einem Schild v2.x - Schema** bleiben dann deaktiviert.
4. Speichern Sie die technischen Zugangsdaten geschützt. Falls MariaDB bereits vorhanden ist, stimmen Sie deren Anbindung und Port mit der IT ab. Standardport: 3306.
5. Übernehmen bzw. konfigurieren Sie das TLS-Zertifikat. Verwenden Sie als Serveradresse den Rechnernamen bzw. die zum Zertifikat passende Adresse.
6. Überprüfen Sie nach Abschluss die laufenden Dienste.

![Auswahl des Zielordners](/bilder/installation/installation-svws-server-ziel-ordner.png)

*Für einen Einzelplatz sind die Standardpfade in der Regel sinnvoll.*

::: info Alternative Migration über den Installer
Der Windows-Installer bietet auch eine direkte Migration aus SchILD-NRW 2 an. Wenn Sie dieses Verfahren wählen, geben Sie den Schemanamen und Schema-Benutzer des neuen Zielschemas und im Migrationsdialog das Quellformat an. Bei einer MDB wählen Sie die gesicherte Datei; bei einem SQL-System geben Sie Host, Schema und ausreichend berechtigte Zugangsdaten der Quelle an. Die getrennte Installation und Migration über den AdminClient ist der empfohlene Weg.

![Auswahl der Quelldatenbank bei direkter Migration](/bilder/installation/installation-svws-server-migration.png)

:::

## 3. Zertifikat und Datenbank einrichten

Installieren Sie das vertrauenswürdige Zertifikat nach der [Anleitung zu HTTPS und Verbindungsdateien](/administration/installation/zertifikate-und-verbindung). Öffnen Sie den SVWS-AdminClient unter `https://servername/admin` und melden Sie sich für das Neuanlegen eines Schemas als MariaDB-root an. Sofern noch kein Schema angelegt oder migriert wurde, legen Sie ein Schema an oder migrieren Sie eine zuvor gesicherte SchILD-2-Datenbank; siehe [Kurzanleitung Migration](https://doku.svws-nrw.de/adminclient/anleitungen/kurzanleitung_migration.html). Prüfen Sie das Ergebnis und melden Sie sich ab.

## 4. SchILD-NRW 3 installieren und verbinden

Starten Sie den passenden SchILD-Installer. Verwenden Sie z. B. `C:\Programme (x86)\SchILD3.0` als Programmverzeichnis und `C:\SVWS-Arbeitsverzeichnis` als Arbeitsverzeichnis. Übernehmen Sie den vorgeschlagenen Programmnamen.

![Auswahl des SchILD-Programmverzeichnisses](/bilder/installation/installationsverzeichnis.png)

*Programmverzeichnis und Arbeitsverzeichnis bleiben getrennt.*

![Auswahl des Arbeitsverzeichnisses](/bilder/installation/arbeitsverzeichnis.png)

*Für das Arbeitsverzeichnis werden die erforderlichen Lese- und Schreibrechte vergeben.*

Starten Sie die Verbindungs-Konfiguration mit den Zugangsdaten des Schemas. Ein Beispiel für den Datenbankserver ist `localhost` mit Port 3306 und für den SVWS-Server `https://localhost` mit Port 443 (sofern das Zertifikat hierzu passt). Speichern Sie die `.con`-Datei in `Connection-Files` nach der [Verbindungsanleitung](/administration/installation/zertifikate-und-verbindung).

## 5. Installation abschließen

Starten Sie SchILD-NRW 3 und den SVWS-Client im Browser. Melden Sie sich mit einem berechtigten persönlichen SchILD-Benutzer im vorgesehenen Schema an. Installieren Sie nach Bedarf die [SVWS-Tools](/administration/installation/svws-tools) und schließen Sie die [Restarbeiten](/administration/installation/arbeitsverzeichnis) ab. Richten Sie auch für Einzelplätze eine geeignete [Datensicherung](/administration/installation/datensicherung) ein.

Die [Windows-Installationsanleitung des SVWS-Servers](https://doku.svws-nrw.de/deployment/Windows-Installer/) ergänzt diese Schritte.
