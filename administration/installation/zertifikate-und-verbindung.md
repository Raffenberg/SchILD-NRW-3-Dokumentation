---
title: "Zertifikate installieren und die Verbindung zu SchILD-NRW 3 einrichten"
---

# Zertifikate installieren und die Verbindung zu SchILD-NRW 3 einrichten

Für die Anmeldung an SchILD-NRW 3 werden sowohl eine Verbindung zur MariaDB als auch eine HTTPS-Verbindung zum SVWS-Server benötigt. Das Zertifikat und die Connection-Datei müssen zur jeweiligen Serverumgebung passen.

## HTTPS-Zertifikat installieren

Der SVWS-Server stellt die Browseranwendungen in der Regel unter Port 443 bereit. Verwenden Sie einen Servernamen, der zum Zertifikat passt. Bei der Windows-Installation kann ein selbstsigniertes Zertifikat erzeugt werden. Der öffentliche Teil wird üblicherweise als `SVWS.cer` im Dokumente-Ordner des installierenden Benutzers gespeichert.

::: warning Wichtig
Importieren Sie ein Zertifikat nur aus einer nachweislich vertrauenswürdigen Quelle und nach Prüfung durch die IT. Bestätigen Sie keine unbekannten Zertifikate und umgehen Sie keine Browserwarnungen. Der private Schlüssel bzw. Keystore verbleibt geschützt auf dem Server. Bei einem bereits vertrauenswürdigen Zertifikat ist der folgende manuelle Import nicht erforderlich.
:::

[![Windows-Zertifikatimport-Assistent](/bilder/installation/installation-svws-server-zertifikat-installieren.png)](/bilder/installation/installation-svws-server-zertifikat-installieren.png)

*Beispiel für die Installation eines geprüften selbstsignierten Zertifikats.*

1. Öffnen Sie die bereitgestellte `SVWS.cer` per Doppelklick oder über **Zertifikat installieren**.
2. Wählen Sie **Lokaler Computer** (Windows-Administrationsrechte erforderlich).
3. Wählen Sie **Alle Zertifikate in folgendem Speicher speichern**.
4. Über **Durchsuchen …** wählen Sie für das geprüfte selbstsignierte Zertifikat **Vertrauenswürdige Stammzertifizierungsstellen**.
5. Bestätigen Sie mit **OK**, **Weiter** und **Fertig stellen**.

Führen Sie dies für jeden zugriffsberechtigten Arbeitsplatz durch bzw. verteilen Sie das Zertifikat zentral mit den Verfahren Ihrer IT. Edge und Chrome nutzen den Windows-Zertifikatsspeicher; Firefox kann abhängig von der Konfiguration eine gesonderte Einstellung benötigen (siehe [SVWS-Windows-Dokumentation](https://doku.svws-nrw.de/deployment/Windows-Installer/)). Rufen Sie `https://servername` auf und vergewissern Sie sich, dass die Verbindung ohne Zertifikatswarnung hergestellt wird.

## Connection-Datei anlegen

Jede Verbindung zu einem Schema wird in einer eigenen `.con`-Datei im Unterordner `Connection-Files` des SVWS-Arbeitsverzeichnisses abgelegt. Die Datei enthält technische Verbindungsangaben; schützen Sie sie vor unberechtigtem Zugriff.

Starten Sie `SchILD_DBConfig.exe` aus dem SchILD-Installationsverzeichnis als Windows-Administrator. Das Programm kann auch direkt nach dem Setup geöffnet werden.

[![Verbindungskonfiguration bei lokaler Installation](/bilder/installation/con-standalone.png)](/bilder/installation/con-standalone.png)

*Beispiel: Lokale Datenbank und lokaler SVWS-Server.*

| Feld | Angabe/Beispiel |
| --- | --- |
| Datenbank – Server | Datenbankhostname ohne `https://`, z. B. `servername` oder bei lokaler Installation `localhost` |
| Datenbank – Port | MariaDB-Port, üblicherweise 3306 |
| Datenbankschema | Exakter Name des im AdminClient eingerichteten Schemas, z. B. `svwsdb` |
| Benutzername / Kennwort | Technischer Benutzer des Schemas und dessen Kennwort, nicht der persönliche SchILD-Benutzer und nicht MariaDB-root |
| SVWS-Server – URL | HTTPS-Adresse des Servers, z. B. `https://servername` |
| SVWS-Server – Port | HTTPS-Port, üblicherweise 443 |
| Beim Verbindungstest berücksichtigen | Aktivieren, damit die HTTPS-Verbindung ebenfalls geprüft wird |
| Proxy-Server | Nur bei Bedarf nach Vorgabe der IT |
| Verzeichnis für die Konfigurationsdatei | `Connection-Files` im tatsächlich verwendeten Arbeitsverzeichnis |
| Name der Konfigurationsdatei | Eindeutiger Name, vorzugsweise identisch mit dem Schema; Endung `.con` wird ergänzt |

Führen Sie den **Verbindungstest** aus. Beide Teilverbindungen müssen erfolgreich sein. Klicken Sie dann auf **Datei speichern** und schließen Sie das Konfigurationsprogramm. Mit **Datei öffnen** lässt sich später eine vorhandene Connection-Datei laden und bearbeiten.

Starten Sie SchILD-NRW 3, wählen Sie die Verbindung und melden Sie sich mit dem persönlichen SchILD-Benutzer an. Die Connection-Datei verwendet lediglich den technischen Datenbankzugang; sie ersetzt nicht die persönliche Anmeldung.

Siehe auch [Eine Datenbank migrieren und mit SchILD-NRW 3 verbinden](/administration/datenbanken/schild-nrw-daten-in-eine-andere-datenbank-uebertragen-migrieren-tutorial) sowie [Installations- und Verbindungsprobleme](/hilfe/probleme/troubleshooting-installation-schild-nrw-3).
