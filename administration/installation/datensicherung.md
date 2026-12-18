---
title: "Datensicherung, Rücksicherung und Testdatenbanken"
---

# Datensicherung, Rücksicherung und Testdatenbanken

Datensicherungen müssen sowohl versehentliche Änderungen als auch den Ausfall der Infrastruktur abdecken. Zuständigkeit, Sicherungsintervalle, Aufbewahrung, Schutz und Wiederherstellung sind zwischen Schule und IT zu vereinbaren.

## Welche Sicherung wofür?

| Verfahren | Zweck |
| --- | --- |
| Automatisierter MariaDB-Dump (SQL) | Regelmäßige technische Datensicherung aller betroffenen Schemata, unabhängig von einer Benutzeranmeldung. |
| Manuelle SQLite-Sicherung aus SchILD-NRW 3 | Arbeitssicherung des ausgewählten Schemas vor risikoreichen Schulprozessen. |
| SQLite-Sicherung im SVWS-AdminClient | Portables Backup eines Schemas, z. B. für eine kontrollierte Rücksicherung in einem anderen Schema. |
| Konsistenter VM-Snapshot (optional) | Kurzfristiger Rückfallpunkt vor einem Update; kein Ersatz für ein unabhängiges Backup. |

Die SQLite-Dateien enthalten Schuldaten. Sie sind genauso sorgfältig zu schützen wie die produktive Schuldatenbank. Ein MariaDB-Dump ist nicht dasselbe wie die SQLite-Sicherung und lässt sich nicht über die SQLite-Wiederherstellung im AdminClient einlesen.

## Automatisierte Sicherung der MariaDB

Die IT richtet eine regelmäßig ausgeführte Sicherung ein, beispielsweise nachts über die Windows-Aufgabenplanung mit `mariadb-dump` (bzw. einem dafür vorgesehenen Sicherungswerkzeug).

1. Definieren Sie die zu sichernden Schemata und das geeignete Backup-Konto mit den erforderlichen Rechten.
2. Konfigurieren Sie Datenbank-Dumps bei laufender MariaDB mit einem konsistenten Verfahren. Verwenden Sie eine geschützte Kennwortablage statt Kennwörtern in ungeschützten Batch-Dateien oder Befehlsargumenten.
3. Speichern Sie die Sicherungen mit eindeutigem Schema, Datum und Uhrzeit. Legen Sie eine Aufbewahrungsstrategie fest und verwenden Sie zusätzlich getrennte, gegen Löschen oder Schadsoftware geschützte Speicherorte.
4. Sichern Sie unabhängig vom Dump auch die relevanten Server-Konfigurationen (einschließlich Keystore), das SchILD-Programmverzeichnis mit Konfigurationen und das SVWS-Arbeitsverzeichnis mit Reports, Dokumenten und Connection-Dateien.
5. Richten Sie Protokollierung und Fehlermeldungen für die Aufgabe ein. Testen Sie regelmäßig die vollständige Rücksicherung in einer getrennten Umgebung.

Diese Strategie kann sich an der 3-2-1-Regel orientieren: mehrere Kopien auf unterschiedlichen Speichermedien, davon mindestens eine getrennt vom Produktivsystem. Die [SVWS-Dokumentation zur Datensicherung](https://doku.svws-nrw.de/deployment/Datensicherung/) beschreibt unterstützte Verfahren. Eine bloße Dateikopie des laufenden MariaDB-Datenverzeichnisses ist kein belastbarer SQL-Dump.

## Manuelle Sicherung aus SchILD-NRW 3

1. Prüfen Sie das Sicherungsverzeichnis unter **Verwaltung ➜ Einstellungen ➜ Globale Einstellungen ➜ Sonstige**.
2. Öffnen Sie **Verwaltung ➜ Datenbank ➜ Datenbank sichern**.
3. Warten Sie auf den Abschluss und prüfen Sie die neue SQLite-Datei im eingestellten Ordner. Die Sicherung gehört zum aktuell geöffneten Schema.

Siehe [Die Datenbank sichern](/administration/datenbanken/datenbank-sichern-verwaltung-datenbank). Die SchILD-Funktion [Datenbank wiederherstellen](/administration/datenbanken/datenbank-wiederherstellen-verwaltung-datenbank) überschreibt das aktuelle Schema; nutzen Sie für eine Spiel-Datenbank daher den AdminClient.

## Manuelle Sicherung im SVWS-AdminClient

1. Rufen Sie `https://servername/admin` auf und melden Sie sich mit einem berechtigten Schema-Admin oder MariaDB-root an.
2. Wählen Sie links das zu sichernde Schema aus.
3. Wählen Sie **Sicherung** bzw. **Backup starten**. Warten Sie auf das Erstellen der SQLite-Datei und speichern Sie sie an einem geeigneten geschützten Speicherort.
4. Prüfen Sie Dateiname, Zeitpunkt und Vollständigkeit; melden Sie sich ab.

## Rücksicherung im AdminClient

::: danger Achtung
Eine Wiederherstellung überschreibt die Daten des ausgewählten Zielschemas. Für das Produktivschema müssen alle Nutzer abgemeldet, technische Zugriffe pausiert und der bestehende Datenbestand zusätzlich gesichert sein. Nutzen Sie ein separates Testschema, wenn Sie den Inhalt nur prüfen möchten.
:::

1. Melden Sie sich im AdminClient mit dem erforderlichen technischen Zugang an.
2. Wählen Sie ausdrücklich das vorgesehene Ziel-Schema.
3. Wählen Sie **Initialisieren/Wiederherstellen ➜ Backup wiederherstellen** und laden Sie die passende SQLite-Sicherungsdatei.
4. Kontrollieren Sie nach dem Abschluss das Ergebnis und achten Sie auf Fehler im Log. Öffnen Sie den Datenbestand erst nach erfolgreicher Prüfung.

Für SQL-Dumps gelten andere Rücksicherungsverfahren; diese führt die IT mit dem zur MariaDB-Sicherung passenden Werkzeug durch.

## Eine Spiel-Datenbank anlegen und verbinden

Für Übungen oder die Kontrolle einer Rücksicherung können Sie eine zusätzliche Datenbank erstellen, ohne produktive Daten zu überschreiben.

1. Im AdminClient als MariaDB-root anmelden und über **+** ein neues Schema mit einem klar unterscheidbaren Namen erstellen, z. B. `svwsdb_spiel`. Richten Sie einen zu diesem Schema berechtigten technischen Schema-Benutzer ein.
2. Nur wenn eine Kopie zulässig und erforderlich ist: die passende SQLite-Sicherung über **Backup wiederherstellen** in das neue Testschema einlesen. Bevorzugen Sie anonymisierte Testdaten. Zugriff auf eine Kopie echter Schuldaten nur für berechtigte Personen; keine produktiven Synchronisationen, E-Mail- oder Exportprozesse von der Testumgebung aus starten.
3. Starten Sie `SchILD_DBConfig.exe`; verwenden Sie Serveradresse, Ports, die technischen Zugangsdaten des Testschemas und den exakten neuen Schemanamen. Führen Sie die Verbindungstests durch.
4. Speichern Sie die zusätzliche Connection-Datei als `svwsdb_spiel.con` in `Connection-Files`. Die produktive `.con`-Datei bleibt unverändert.
5. Beim Öffnen von SchILD-NRW 3 wählen Sie bewusst die Spiel-Datenbank aus. Kontrollieren Sie vor jeder Übung den ausgewählten Datenbestand. Trennen Sie benötigte Arbeitsdateien bzw. das Arbeitsverzeichnis bei Bedarf zusätzlich.

Siehe [Connection-Datei erstellen](/administration/installation/zertifikate-und-verbindung) und [Schematamanagement im SVWS-AdminClient](https://doku.svws-nrw.de/adminclient/apps/schemata/). Löschen Sie Testkopien durch die zuständige IT, sobald sie nicht mehr benötigt werden.
