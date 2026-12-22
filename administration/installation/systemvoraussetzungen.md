---
title: "Systemvoraussetzungen klären"
---

# Systemvoraussetzungen klären

Prüfen Sie mit der IT vor der Bestellung oder Installation, welche Komponenten auf welchem System betrieben werden. Die Anforderungen unterscheiden sich zwischen Einzelplatz, Windows-Server und anderen Installationsformen.

## Arbeitsplätze

- SchILD-NRW 3 benötigt einen unterstützten Windows-Arbeitsplatz und einen erreichbaren SVWS-Server in passender Version.
- Für die browserbasierten Anwendungen verwenden Sie einen aktuellen unterstützten Browser (z. B. Edge, Chrome oder Firefox).
- Installations- und Zertifikatsänderungen erfordern die entsprechenden Windows-Administrationsrechte. Für den späteren Betrieb sind diese Rechte nicht erforderlich.
- Für die Bildschirmarbeit empfiehlt die [SVWS-Windows-Dokumentation](https://doku.svws-nrw.de/deployment/Windows-Installer/) mindestens Full HD (1920 × 1080).

## Server

Der SVWS-Server kann unter Windows oder Linux sowie als Container betrieben werden. Die [aktuellen Installationsverfahren](https://doku.svws-nrw.de/deployment/) nennen die jeweiligen Softwareanforderungen. Eine Windows-11-Versionsnummer ist keine Bezeichnung für eine unterstützte Windows-Server-Version.

Die Windows-Installationsanleitung nennt 16 GB RAM als Orientierung für eine Mehrbenutzerumgebung mit weiteren Diensten; der SVWS-Dienst allein benötigt nicht zwangsläufig so viel. Bemessen Sie CPU, RAM und freien Speicher für MariaDB, Serverdienst, Datenbestand, gleichzeitige Nutzer, Sicherungen, Protokolle und Updates. Auf einem Server mit mehreren Schulen ist entsprechend mehr Kapazität zu planen.

Eine Installation auf einem NAS wird nicht unterstützt.

## Netzwerk und Rechte

[![Verteilung der Komponenten und Freigaben im Verwaltungsnetz.](/bilder/installation/serverinstallation-schule-svws-und-schild3.png)](/bilder/installation/serverinstallation-schule-svws-und-schild3.png)

*Beispiel für eine schulische Server-Client-Installation.*

- Der SVWS-Server und die MariaDB gehören in das geschützte Verwaltungsnetz. Kein direkter Zugriff aus dem pädagogischen Netz oder aus dem Internet. Für Online-Notenerfassung ist [WeNoM](https://doku.svws-nrw.de/svws-wenom/) vorgesehen.
- Für SVWS ist HTTPS standardmäßig auf Port 443 vorgesehen. SchILD-NRW 3 benötigt derzeit zusätzlich die Verbindung zur MariaDB (Standardport 3306). Die Ports nur für berechtigte Systeme freigeben. Eine Verbindung zu einem anderen Datenbankserver kann abweichende Ports nutzen.
- Ein stabiler Servername und ein dazu passendes vertrauenswürdiges Zertifikat sind für die Clients vorzusehen.
- SchILD-Programmverzeichnis: Leserechte für die berechtigten Anwender; Schreibrechte nur für administrative Aktualisierungen.
- SVWS-Arbeitsverzeichnis: abgestufte Lese- und Schreibrechte für berechtigte Windows-Nutzer und Dienste. Sicherungsdateien, Dokumente und technische Zugänge besonders schützen.
- Klären Sie Zuständigkeiten für Wartung, Sicherung und Wiederherstellung.

Für die anschließende Einrichtung wählen Sie [Windows-Server und Clients](/administration/installation/installation-svws-server-und-schild-nrw-3) oder [Einzelplatzinstallation](/administration/installation/einzelplatzinstallation).
