---
title: "SVWS-Server und SchILD-NRW 3 im Windows-Netzwerk installieren"
---

# SVWS-Server und SchILD-NRW 3 im Windows-Netzwerk installieren

Diese Anleitung beschreibt die Einrichtung auf einem Windows-Server mit mehreren Windows-Arbeitsplätzen im Verwaltungsnetz. SVWS-Server und MariaDB laufen als Dienste; SchILD-NRW 3 kann zentral aus einer Freigabe gestartet oder auf jedem Arbeitsplatz separat installiert werden.

## Ablaufplakate

[![Ablaufplakat der technischen Installation mit 21 Schritten und sechs Phasen.](/bilder/installation/svws-umstiegsfahrplan-administration-a2.svg)](/dateien/installation/svws-umstiegsfahrplan-administration-a2.pdf)

[Installationsfahrplan für Administratoren als PDF herunterladen (DIN A2)](/dateien/installation/svws-umstiegsfahrplan-administration-a2.pdf)

::: details Umstiegsfahrplan für die Schule (Vorschau)

[![Umstiegsfahrplan für Schule und Schulleitung.](/bilder/installation/svws-umstiegsfahrplan-schule-a2.svg)](/dateien/installation/svws-umstiegsfahrplan-schule-a2.pdf)

:::

[Umstiegsfahrplan für Schulen als PDF herunterladen (DIN A2)](/dateien/installation/svws-umstiegsfahrplan-schule-a2.pdf)

::: details Updatefahrplan für Administratoren (Vorschau)

[![Updatefahrplan für Administratoren.](/bilder/installation/svws-updatefahrplan-administration-a2.svg)](/dateien/installation/svws-updatefahrplan-administration-a2.pdf)

:::

[Updatefahrplan als PDF herunterladen (DIN A2)](/dateien/installation/svws-updatefahrplan-administration-a2.pdf)

## Voraussetzungen und Vorbereitungen

<a id="zeitpunkt-des-umstiegs"></a>
<a id="vorbereitende-maßnahmen"></a>

Stimmen Sie mit der Schule den Wechseltermin, die kompatiblen Versionen sowie die technischen Voraussetzungen ab.

- [Zeitpunkt des Umstiegs und vorbereitende Maßnahmen](/administration/installation/umstieg-vorbereiten)
- [Systemvoraussetzungen](/administration/installation/systemvoraussetzungen)
- [Programmbausteine und Speicherorte](/administration/installation/hinweise-fuer-it-dienstleister)
- [Datenbankschemata und Benutzer](/einstieg/grundlagen/faq)

## SVWS-Server auf dem Windows-Server installieren {#installation-des-svws-servers-auf-dem-windows-server}

1. Laden Sie den zum vorgesehenen SchILD-Programmstand passenden [SVWS-Windows-Installer](https://github.com/SVWS-NRW/SVWS-Server/releases) herunter. Starten Sie die Datei `win64-installer-x.y.z.exe` als Administrator und akzeptieren Sie die Lizenzvereinbarung.

![Auswahl der Installationsverzeichnisse](/bilder/installation/installation-svws-server-ziel-ordner.png)

2. Prüfen Sie die gewählten Installations- und Datenpfade. Server-Programm-, Daten- und Konfigurationsverzeichnisse dürfen normalen Anwendern nicht zugänglich sein.

![Konfigurationsmöglichkeiten des SVWS-Installers](/bilder/installation/installation-svws-server-konfiguration.png)

3. Wählen Sie die benötigten Komponenten. Für die empfohlene Migration über den AdminClient lassen Sie **Erstelle ein neues Schema** und **Migriere aus einem Schild v2.x - Schema** deaktiviert. Wenn MariaDB mitinstalliert wird, notieren Sie das root-Kennwort geschützt. Legen Sie den MariaDB-Port passend zur Umgebung fest (Standard 3306).
4. Konfigurieren Sie das Zertifikat bzw. den vorgesehenen Keystore für eine vertrauenswürdige HTTPS-Verbindung mit dem tatsächlichen Servernamen.

![Angaben zum Zertifikat](/bilder/installation/installation-svws-server-zertifikat.png)

5. Starten Sie den Installationsvorgang. Der Installer installiert die ausgewählten Komponenten und registriert die benötigten Dienste. Prüfen Sie nach Abschluss, ob MariaDB und der SVWS-Server laufen.

![Fortschritt der Installation](/bilder/installation/installation-svws-server-installationsprozess.png)

Details zu Installationsoptionen: [Windows-Installation des SVWS-Servers](https://doku.svws-nrw.de/deployment/Windows-Installer/).

## Zertifikat installieren und Schuldaten migrieren

Installieren Sie auf den berechtigten Clients das geprüfte Zertifikat gemäß [Zertifikate und Verbindung](/administration/installation/zertifikate-und-verbindung). Rufen Sie anschließend `https://servername/admin` im Browser auf.

1. Melden Sie sich am SVWS-AdminClient mit dem MariaDB-root-Zugang an.
2. Legen Sie über **+** ein neues Schema mit eindeutiger Bezeichnung und technischem Schema-Benutzer an bzw. wählen Sie die Migration in ein neues Schema.
3. Wählen Sie die gesicherte SchILD-2-Quelle (Access-MDB oder unterstütztes Datenbanksystem) und geben Sie die erforderlichen Zugangs- bzw. Quelldaten an.
4. Starten Sie die Migration. Warten Sie auch bei längerer Dauer auf deren Abschluss. Prüfen Sie das Migrationslog und das Schema; bei Fehlern nicht weiter in den Produktivbetrieb wechseln.
5. Dokumentieren Sie Schema-Name, technischen Benutzer, Kennwort, Servernamen und die verwendeten Ports geschützt.

Siehe [Kurzanleitung Migration](https://doku.svws-nrw.de/adminclient/anleitungen/kurzanleitung_migration.html) und [Installations- und Verbindungsprobleme](/hilfe/probleme/troubleshooting-installation-schild-nrw-3).

## Programmfreigabe und Arbeitsverzeichnis {#einrichten-einer-datenpartition-mit-ordnerstruktur}

Richten Sie nach Möglichkeit eine Datenpartition mit getrennten Programm-, Benutzer- und Gruppenverzeichnissen ein. Beispiel:

| Serverordner | Beispiel Clientpfad | Berechtigung |
| --- | --- | --- |
| `D:\Programme\SchILD-NRW3` | `P:\SchILD-NRW3` | Anwender lesen und ausführen |
| `D:\Gruppen\SVWS-Arbeitsverzeichnis` | `G:\SVWS-Arbeitsverzeichnis` | Lese-/Schreibzugriff abgestuft nach Rolle |
| `D:\Users` | Persönliche Freigaben | Individuelle Rechte |

Verwenden Sie für die Arbeitsplätze einheitliche Netzlaufwerke oder UNC-Pfade. Server-Programmdateien des SVWS-Servers und MariaDB-Daten werden nicht für Anwender freigegeben.

## SchILD-NRW 3 bereitstellen {#installation-von-schild-nrw-3}

Laden Sie das passende [SchILD-NRW-3-Installationspaket](https://github.com/SVWS-NRW/Schild-NRW-3/releases) herunter. Installieren Sie SchILD-NRW 3 zentral im vorgesehenen Programmordner oder auf jedem Arbeitsplatz.

![Programmverzeichnis bei Server-Client-Installation](/bilder/installation/installationsverzeichnis-server.png)

![Arbeitsverzeichnis bei Server-Client-Installation](/bilder/installation/arbeitsverzeichnis-server.png)

Geben Sie beim Setup das vorgesehene Programm- und Arbeitsverzeichnis an. Bei einer lokalen Installation auf einem Client mit bereits bestehendem Server installieren Sie nur SchILD-NRW 3: weder eine zweite MariaDB noch einen zweiten SVWS-Server. Verwenden Sie die vorhandene freigegebene Arbeitsstruktur. Bei zentraler Installation muss `GroupDir` in der `Admin.ini` auf den Pfad zeigen, unter dem die Arbeitsplatzrechner das Arbeitsverzeichnis erreichen (z. B. `G:\SVWS-Arbeitsverzeichnis`), nicht auf den rein serverlokalen Pfad.

## Connection-Datei erstellen {#die-verbindung-mit-schild-dbconfig-exe-konfigurieren}

![Beispiel einer Connection-Datei im Netzwerk](/bilder/installation/con-server-client.png)

Starten Sie `SchILD_DBConfig.exe` und tragen Sie den Datenbank-Host (ohne HTTPS), den tatsächlichen MariaDB-Port, Schemanamen und technischen Benutzer sowie die SVWS-URL mit HTTPS und Port ein. Führen Sie beide Verbindungstests durch. Speichern Sie die Datei nach dem Schemanamen im Unterordner `Connection-Files` des gemeinsamen Arbeitsverzeichnisses. Die [Anleitung zur Verbindung](/administration/installation/zertifikate-und-verbindung) erklärt die einzelnen Felder.

## Restarbeiten und Freigabe {#start-der-programme}

- [SVWS-Tools installieren](/administration/installation/svws-tools) und den Aufruf unter `https://servername/app/start` testen.
- [Reports, Dokumente und Einstellungen übernehmen](/administration/installation/arbeitsverzeichnis).
- Auf allen Clients SchILD-NRW 3 und SVWS-Startseite als Verknüpfungen bereitstellen, Anmeldung und Datenbestand testen.
- [Automatisierte Datensicherung einrichten](/administration/installation/datensicherung) und Wiederherstellung prüfen.
- Mit der Schule die erfolgreiche Abnahme abstimmen.

## Weitere Anleitungen

<a id="übersicht-über-die-programmbausteine"></a>
<a id="wichtige-begriffe-und-konzepte"></a>
<a id="datenbank-schema"></a>
<a id="die-unterschiedlichen-nutzer"></a>
<a id="die-ordnerstruktur"></a>
<a id="was-sollte-nach-der-installation-vorhanden-sein"></a>
<a id="installationsumfang"></a>
<a id="installation-des-svws-servers"></a>
<a id="installation-des-ssl-zertifikats"></a>
<a id="start-des-svws-client-im-browser"></a>
<a id="einzelplatzinstallation"></a>
<a id="installationsanleitungen-als-video-tutorials"></a>
<a id="windows-server-client-installation"></a>
<a id="update-der-programme"></a>
<a id="admin-ini"></a>
<a id="parameter"></a>
<a id="erläuterung"></a>
<a id="groupdir"></a>
<a id="keepconnectionalive"></a>
<a id="maxe-mails"></a>
<a id="smtp-angaben"></a>
<a id="deinstallieren-der-programme"></a>
<a id="deinstallation-über-die-einstellungen-von-windows"></a>
<a id="batch-datei-als-alternative"></a>
<a id="testen-und-melden-von-fehlern-in-schild-nrw-3"></a>

Die früher in diesem Artikel zusammengefassten Themen finden Sie nun in den gezielten Fachartikeln:

- [Programmbausteine](/administration/installation/hinweise-fuer-it-dienstleister), [Datenbankschemata und Benutzer](/einstieg/grundlagen/faq), [Einzelplatzinstallation](/administration/installation/einzelplatzinstallation)
- [Zertifikate und Verbindung](/administration/installation/zertifikate-und-verbindung), [Arbeitsverzeichnis und Restarbeiten](/administration/installation/arbeitsverzeichnis), [Admin.ini](/administration/installation/admin-ini)
- [Updates und Logs](/administration/installation/updates-und-logs), [Deinstallation](/administration/installation/deinstallation), [Support und wichtige Links](/administration/installation/wichtige-links)
