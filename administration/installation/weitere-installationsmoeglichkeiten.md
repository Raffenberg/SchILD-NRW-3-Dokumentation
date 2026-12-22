---
title: "Weitere Installationsmöglichkeiten des SVWS-Servers"
---

# Weitere Installationsmöglichkeiten des SVWS-Servers

Neben der Windows-Installation sind auch andere Betriebsmodelle möglich. Diese betreffen die Server-Seite; SchILD-NRW 3 bleibt ein Windows-Programm und benötigt eine kompatible, erreichbare SVWS-Server-Instanz.

- **Linux:** Installation des SVWS-Servers mit dem Linux-Installationsverfahren.
- **Container:** Bereitstellung des SVWS-Servers in einer dafür unterstützten Containerumgebung.
- **Getrennter Datenbankserver:** Anbindung einer geeigneten MariaDB-Instanz; prüfen Sie die tatsächlichen Netzwerkpfade, Rechte und die Unterstützung Ihrer Architektur.
- **Rechenzentrum:** Bereitstellung für eine oder mehrere Schulen mit voneinander getrennten Schemata und technischen Zugängen.

Die jeweils gültigen Installationsverfahren und Systemvoraussetzungen werden in der [SVWS-Dokumentation – Installation](https://doku.svws-nrw.de/deployment/) beschrieben. Stimmen Sie Sonderarchitekturen vorab mit den Verantwortlichen ab; die Möglichkeit, eine MariaDB-Verbindung herzustellen, ist noch keine Aussage über die Unterstützung eines bestimmten Cluster- oder Hochverfügbarkeitskonzepts.

Die Installation auf einem NAS wird nicht unterstützt.

Die SchILD-spezifischen Schritte bleiben unverändert: [Verbindung und Zertifikat](/administration/installation/zertifikate-und-verbindung), [Arbeitsverzeichnis und Einstellungen](/administration/installation/arbeitsverzeichnis) sowie [Datensicherung](/administration/installation/datensicherung).
