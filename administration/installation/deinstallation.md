---
title: "SVWS-Server und SchILD-NRW 3 deinstallieren"
---

# SVWS-Server und SchILD-NRW 3 deinstallieren

Eine Deinstallation kann erforderlich sein, wenn eine Testumgebung entfernt oder ein Server vollständig neu eingerichtet wird. Für normale Updates ist sie nicht notwendig.

::: danger Achtung
Bei vollständiger Entfernung von MariaDB-Datenverzeichnissen, Konfigurationen oder Arbeitsdateien können Schuldaten unwiederbringlich verloren gehen. Sichern und prüfen Sie vorher alle benötigten Daten, Konfigurationen, Zertifikate, Connection-Dateien, Reports und Dokumente. Stellen Sie sicher, dass keine anderen Schulen oder Dienste dieselbe MariaDB verwenden.
:::

## Deinstallation über Windows

Beenden Sie die Anwendungen auf den Clients und stimmen Sie die Abschaltung mit der Schule ab. Deinstallieren Sie die gewünschten Programme über **Einstellungen ➜ Apps ➜ Installierte Apps**. Prüfen Sie, ob die zugehörigen Dienste entfernt wurden.

Nach einer Deinstallation können noch Dateien verbleiben, beispielsweise unter:

- `C:\Programme (x86)\SchILD3.0`
- `C:\Programme\SVWS-Server`
- `C:\ProgramData\SVWS-Server` (enthält ggf. weiterhin die Datenbanken)
- `C:\SVWS-Arbeitsverzeichnis\Connection-Files`

Löschen Sie verbleibende Dateien nur nach ausdrücklicher Prüfung des tatsächlichen Pfades, der vorhandenen Sicherung und der Zuständigkeit. Das SVWS-Arbeitsverzeichnis mit den schulischen Arbeitsdateien im Regelfall erhalten. `ProgramData` ist standardmäßig ausgeblendet.

## Batch-Datei als Alternative

Für ältere Installationen steht ein administratives Hilfsskript zur Entfernung der Programmdateien, Dienste und Connection-Dateien bereit:

[Delete SVWS-Server and SchILD-NRW 3.zip herunterladen](/dateien/installation/delete-svws-server-and-schild-nrw-3.zip)

Das Skript kann Daten und Registry-Einträge löschen. Entpacken Sie das Archiv, öffnen Sie die Batch-Datei im Editor und prüfen Sie alle vorgesehenen Pfade und Aktionen, bevor Sie es ggf. als Administrator ausführen. Die IT entscheidet, ob das Skript für die tatsächliche Installation geeignet ist; verwenden Sie es nicht ungeprüft auf produktiven Systemen.

Siehe [Datensicherung](/administration/installation/datensicherung) und die [Windows-Installationsdokumentation des SVWS-Servers](https://doku.svws-nrw.de/deployment/Windows-Installer/).
