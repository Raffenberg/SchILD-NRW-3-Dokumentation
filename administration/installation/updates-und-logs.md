---
title: "SVWS-System aktualisieren und Server-Logs auswerten"
---

# SVWS-System aktualisieren und Server-Logs auswerten

Aktualisieren Sie SVWS-Server, SchILD-NRW 3 und bei Bedarf SVWS-Tools koordiniert. Der Ablauf unterscheidet sich von einer Neuinstallation: Der vorhandene Datenbestand bleibt erhalten und wird bei Bedarf auf die neue technische Revision gebracht.

[![Technischer Updatefahrplan in sechs Phasen mit Prüfpunkten und Rückfallstrategie.](/bilder/installation/svws-updatefahrplan-administration-a2.svg)](/dateien/installation/svws-updatefahrplan-administration-a2.pdf)

[Updatefahrplan für Administratoren als PDF herunterladen (DIN A2)](/dateien/installation/svws-updatefahrplan-administration-a2.pdf)

## 1. Update vorbereiten und sichern

1. Lesen Sie die Release-Hinweise und stimmen Sie Server-, SchILD- und Tool-Versionen ab. Die [offiziellen Releases](/administration/installation/wichtige-links) sind dort verlinkt.
2. Vereinbaren Sie ein Wartungsfenster. Offene Notendateien und begonnene Schulprozesse abschließen; SchILD und Browserzugänge schließen bzw. sperren sowie schreibende Schnittstellen pausieren. Betriebssystemupdates getrennt planen.
3. Sichern Sie alle betroffenen Schemata, Serverkonfiguration (inklusive Zertifikat/Keystore), Programmordner und Arbeitsverzeichnis. Prüfen Sie die Sicherungen. Bei VM-Betrieb kann nach Stoppen der SVWS- und MariaDB-Dienste ein konsistenter Snapshot erstellt werden.
4. Legen Sie fest, wann ein Update abgebrochen und auf den bisherigen Gesamtstand zurückgekehrt wird. Bei mehreren Servern zunächst eine Testinstanz aktualisieren.

## 2. SVWS-Server aktualisieren

Starten Sie den passenden Windows-Installer mit administrativen Rechten. Er erkennt die bestehende Installation und bietet die Aktualisierung der Komponenten an. Wählen Sie nur die vorgesehenen Komponenten (SVWS-Server mit passendem JDK, ggf. geplantes MariaDB-Update). Übernehmen Sie das bestehende Installationsziel.

[![Aktualisierung ausgewählter Komponenten im Installer](/bilder/installation/svws-server-installation-update.png)](/bilder/installation/svws-server-installation-update.png)

::: warning Wichtig
Lassen Sie die Optionen **Erstelle ein neues Schema** und **Migriere aus einem Schild v2.x - Schema** ausgeschaltet. Es handelt sich nicht um eine erneute Migration aus SchILD-NRW 2.
:::

Nach Abschluss überprüfen Sie die Dienste und Startprotokolle. Rufen Sie den AdminClient auf und prüfen Sie die Revision und den Zustand aller betroffenen Schemata.

## 3. SchILD-NRW 3 und SVWS-Tools aktualisieren

- Entpacken Sie das zur neuen Serverversion passende SchILD-Update-ZIP in das bestehende SchILD-Programmverzeichnis und ersetzen Sie die Programmdateien (oder nutzen Sie den freigegebenen Installer). Die lokalen Konfigurationen und das Arbeitsverzeichnis bleiben erhalten; kontrollieren Sie `Admin.ini` und Connection-Dateien.
- Bei zentraler Programmfreigabe aktualisieren Sie diese, bei lokalen Installationen alle betroffenen Clients.
- Sichern Sie den Tools-Ordner, ersetzen Sie die alten Paketdateien durch die neue Version und prüfen Sie `AppsPath`. Starten Sie den SVWS-Dienst neu (siehe [SVWS-Tools](/administration/installation/svws-tools)).

## 4. Prüfen und freigeben

Melden Sie sich in SchILD-NRW 3 und im SVWS-Client an. Prüfen Sie `https://servername/app/start`, Schülerdaten, typische Prozesse, Reports, Dokumentenverwaltung, ggf. WeNoM und weitere Anbindungen sowie die Sicherungsaufgabe. Dokumentieren Sie Versionen und Ergebnis. Erst dann darf die Schule den Betrieb wieder aufnehmen.

Bei Fehlern sichern Sie zunächst die Logs und klären die Ursache. Wenn das festgelegte Rückfallkriterium erreicht ist, stellen Sie den zusammengehörigen Stand von Server, Datenbank, Konfiguration, SchILD und Tools wieder her. Eine alte Serverversion darf nicht einfach gegen eine bereits aktualisierte Datenbank betrieben werden. Vor dem Rückfall darf der produktive Betrieb nicht wieder freigegeben worden sein, da sonst zwischenzeitliche Änderungen verloren gehen können.

Die [SVWS-Dokumentation – Update des SVWS-Servers](https://doku.svws-nrw.de/deployment/UpdateSVWS/) beschreibt das Vorgehen ausführlicher, auch für andere Installationsformen.

## svwsconfig.json

Typischer Windows-Pfad: `C:\ProgramData\SVWS-Server\res\svwsconfig.json`. Die Datei enthält die Konfiguration des Servers, u. a. Datenbankverbindung, Schema-Zuordnungen und AppsPath. Sie kann sensible Zugangsdaten enthalten.

- Sichern Sie die Datei vor jeder Änderung.
- Ändern Sie nur die dokumentierten, benötigten Parameter. Achten Sie auf gültige JSON-Syntax einschließlich korrekt maskierter Windows-Pfade.
- Prüfen Sie nach einem Update, ob die bisherigen Einstellungen noch korrekt und für die Version vorgesehen sind.
- Starten Sie den SVWS-Dienst nach einer Konfigurationsänderung neu und kontrollieren Sie die Logs. Veröffentlichen oder versenden Sie die Konfigurationsdatei nicht unbereinigt.

Details: [SVWS-Einrichtung](https://doku.svws-nrw.de/deployment/) und [AppsPath für Tools](/administration/installation/svws-tools).

## Logs auswerten

Die Logs der Standard-Windows-Installation befinden sich unter `C:\ProgramData\SVWS-Server\logs`. Der Ordner `ProgramData` ist standardmäßig ausgeblendet; geben Sie den Pfad im Explorer ein. Die Protokolle des Windows-Installers können zusätzlich im temporären Verzeichnis des installierenden Windows-Benutzers liegen.

1. Notieren Sie Zeitpunkt, Versionen, Schema (bei Weitergabe anonymisieren) und genauen fehlerhaften Vorgang.
2. Prüfen Sie bei einem Startproblem die Dienste MariaDB und SVWS-Server.
3. Öffnen Sie insbesondere `svws_server_service.out.log` und die weiteren vorhandenen Fehlerprotokolle. Suchen Sie im relevanten Zeitraum nach Fehlern oder Exceptions und lesen Sie die Umgebung des ersten Fehlers, nicht bloß die letzte Folgefehlermeldung. Bei Migrationen finden sich im Ausgabeprotokoll Hinweise auf betroffene Verarbeitungsschritte.
4. Prüfen Sie anhand des Logs, ob etwa die Verbindung, Konfiguration, Schema-Aktualisierung oder Migration fehlgeschlagen ist.
5. Entfernen Sie vor Weitergabe personenbezogene Daten, Kennwörter, Serveradressen und andere vertrauliche Angaben. Geben Sie dem Support den relevanten Ausschnitt und die Schritte zur Reproduktion.

Weitere Hilfe: [Installations- und Verbindungsprobleme](/hilfe/probleme/troubleshooting-installation-schild-nrw-3) und [Probleme und Support](/hilfe/probleme).
