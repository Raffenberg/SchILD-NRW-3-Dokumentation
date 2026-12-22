---
title: "Zeitpunkt und Datenbestand für den Umstieg vorbereiten"
---

# Zeitpunkt und Datenbestand für den Umstieg vorbereiten

Die Schule legt gemeinsam mit dem IT-Dienstleister den Zeitpunkt des Produktivwechsels von SchILD-NRW 2 zu SchILD-NRW 3 fest. Eine Testinstallation kann schon vorher parallel betrieben werden. Arbeiten Sie nach der endgültigen Migration nicht gleichzeitig in unterschiedlichen produktiven Datenbeständen.

## Zeitpunkt des Umstiegs

Vor dem Wechsel sollten alle begonnenen Abläufe in SchILD-NRW 2 abgeschlossen sein:

- Sind alle Notendateien eingespielt?
- Ist die Blockung in die Leistungsdaten überführt?
- Müssen noch Daten nach SchILD-NRW 2 zurückgespielt werden?
- Werden noch Exporte aus einem gewohnten Prozess benötigt?
- Steht unmittelbar ein komplexer Prozess (z. B. Zeugniserstellung oder Statistik) bevor?

Klären Sie offene Punkte vor dem endgültigen Datenabzug. Testen Sie anschließend mit einer Kopie die typischen Abläufe Ihrer Schule. Bei parallelen Installationen auf demselben Windows-Rechner kann die Registrierung der Statistik-DLLs Konflikte verursachen; siehe [Installations- und Verbindungsprobleme](/hilfe/probleme/troubleshooting-installation-schild-nrw-3).

[![Ablaufplakat für Schule und Schulleitung: Termin, Entscheidung, Datenvorbereitung, Umstieg und Freigabe.](/bilder/installation/svws-umstiegsfahrplan-schule-a2.svg)](/dateien/installation/svws-umstiegsfahrplan-schule-a2.pdf)

[Umstiegsfahrplan für Schulen als PDF herunterladen (DIN A2)](/dateien/installation/svws-umstiegsfahrplan-schule-a2.pdf)

## Vorbereitende Maßnahmen

Führen Sie die folgenden Schritte in SchILD-NRW 2 durch. Öffnen Sie die Datenbank zuvor mit einer aktuellen SchILD-2-Version, damit das technische Datenbankschema auf dem benötigten Stand ist.

1. **Datenbank sichern:** Sichern Sie den vollständigen Ausgangsbestand. Stellen Sie sicher, dass keine anderen Personen auf die Datenbank zugreifen.
2. **$$$$-Klassen löschen:** Sichten Sie in der Klassen-/Versetzungstabelle auch die unsichtbaren Klassen. Filtern und löschen Sie die zur Entfernung vorgesehenen Schülerinnen und Schüler in diesen Klassen, anschließend die $$$$-Klasse. Prüfen Sie den Filter vor der Löschung.
3. **Papierkorb leeren:** Rufen Sie **Auswahl ➜ Papierkorb zeigen** auf und löschen Sie die dort befindlichen Schülerinnen und Schüler.
4. **Datensätze reduzieren:** Rufen Sie **Extras ➜ Löschfristen prüfen** auf und löschen Sie Daten gemäß den geltenden Aufbewahrungs- und Löschfristen (VO-DV I und VO-DV II).
5. **Datenbank automatisch prüfen:** Rufen Sie **Extras ➜ Automatische Prozesse ausführen** auf. Die grundlegende Konsistenz der Datenbank wird geprüft und erforderliche Konsistenzen werden ergänzt.
6. **Access-Datenbank komprimieren und reparieren:** Rufen Sie **Datei ➜ Datenbank komprimieren und reparieren** auf, sofern Sie eine Access-Datenbank einsetzen.
7. **Optional Migrationstool:** Bei hartnäckigen Problemen kann die Übertragung in eine neue SchILD-NRW-2-Access-Datenbank mit dem SchILD-2-Migrationstool helfen.
8. **Erneut sichern:** Sichern Sie den bereinigten Datenbankstand. Bewahren Sie auch die ursprüngliche Sicherung auf.

Zum endgültigen Umstieg sperren Sie weitere Änderungen in SchILD-NRW 2 und verwenden den abschließend gesicherten Stand als Migrationsquelle. Unterstützte Quellen sind Access (MDB), MariaDB, MySQL und Microsoft SQL Server; Details beschreibt die [SVWS-Migrationsanleitung](https://doku.svws-nrw.de/deployment/Datenmigration/).

## Migration und Abnahme

Empfohlen wird die Installation des SVWS-Servers ohne neues Schema und die anschließende Migration im SVWS-AdminClient. Prüfen Sie das Migrationsprotokoll, den aktuellen Lernabschnitt, Stichproben des Datenbestands und die zentralen Schulprozesse. Geben Sie die neue Umgebung erst frei, wenn die Migration und die [Arbeitsplatz- und Funktionstests](/administration/installation/arbeitsverzeichnis#abschluss-der-einrichtung) erfolgreich waren.
