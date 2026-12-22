---
title: "SVWS-Arbeitsverzeichnis einrichten und Restarbeiten abschließen"
---

# SVWS-Arbeitsverzeichnis einrichten und Restarbeiten abschließen

Das SVWS-Arbeitsverzeichnis enthält die Dateien für die tägliche Arbeit in SchILD-NRW 3. Es bleibt bei Programmupdates unabhängig vom SchILD-Installationsverzeichnis erhalten. Bei einer Serverinstallation verwenden die Arbeitsplatzrechner das gemeinsame Arbeitsverzeichnis über eine Freigabe.

## Ordner und Rechte festlegen

Ein Beispiel für die Struktur:

```text
SVWS-Arbeitsverzeichnis/
├── Connection-Files/
│   └── svwsdb.con
├── SchILD-Reports/
│   └── alte Reports/
├── Dokumentenverwaltung/
├── Sicherungen/
└── tools/
```

Das Setup kann bereits Verzeichnisse angelegt haben. Ergänzen Sie nur die fehlenden. Vergeben Sie die für die jeweiligen Aufgaben benötigten Windows-Rechte. Insbesondere Connection-Dateien, Dokumente, Sicherungen und Tools dürfen nicht für unberechtigte Personen zugänglich oder veränderbar sein. Administratoren pflegen die zentralen Programmdateien. Der SVWS-Dienst benötigt Zugriff auf den verwendeten Tools-Ordner.

Der Pfad zum Arbeitsverzeichnis steht in `Admin.ini` im SchILD-Programmverzeichnis. Achten Sie bei einer Netzwerkinstallation darauf, dass der Pfad aus Sicht des Clients gültig ist. Siehe [Admin.ini konfigurieren](/administration/installation/admin-ini).

## Reports bereitstellen

1. Prüfen Sie, ob die aktuelle Basisreportsammlung im Unterverzeichnis `SchILD-Reports` vorhanden ist. Bei Bedarf laden Sie die passende Sammlung herunter; folgen Sie [Basisreportsammlung herunterladen und aktualisieren](/reporting/basisreports/basisreportsammlung-herunterladen-und-aktualisieren).
2. Legen Sie innerhalb von `SchILD-Reports` einen Ordner `alte Reports` an. Kopieren Sie die bisherigen Schulreports aus SchILD-NRW 2 dorthin. Überschreiben Sie nicht unbesehen die mitgelieferten aktuellen Reports.
3. Prüfen Sie die benötigten alten Reports auf ihre Kompatibilität mit SchILD-NRW 3, insbesondere Datenquellen und RAP-Funktionen. Verwenden Sie vorerst die neue Basisreportsammlung, wo sie den Bedarf abdeckt.
4. Installieren Sie bei Bedarf die [Zeugnisformulare für Ihre Schulform](/reporting/zeugnisformulare/zeugnisformulare-herunterladen-und-aktualisieren).

## Dokumentenverwaltung übernehmen

Legen Sie den Ordner `Dokumentenverwaltung` an. Kopieren Sie die bestehenden Ordner und Dateien aus der SchILD-NRW-2-Dokumentenverwaltung unter Beibehaltung der Struktur in diesen Ordner. Bewahren Sie den ursprünglichen Bestand bis zur Abnahme auf.

Starten Sie SchILD-NRW 3 mit einem berechtigten Administrationsbenutzer und hinterlegen Sie unter **Verwaltung ➜ Einstellungen ➜ Dokumentenverwaltung** den aus Sicht der Arbeitsplätze gültigen Pfad zum neuen Ordner. Öffnen Sie stichprobenartig vorhandene Dokumente und prüfen Sie die Zuordnung.

## Sicherungsverzeichnis einstellen

Legen Sie im SVWS-Arbeitsverzeichnis den Ordner `Sicherungen` an. Hinterlegen Sie diesen unter **Verwaltung ➜ Einstellungen ➜ Globale Einstellungen ➜ Sonstige** als Sicherungsverzeichnis. Siehe [Die Datenbank sichern](/administration/datenbanken/datenbank-sichern-verwaltung-datenbank).

Dieser Ordner dient der Arbeitssicherung. Die unabhängige [automatisierte Datensicherung](/administration/installation/datensicherung) braucht ein getrenntes Sicherungsziel.

## Abschluss der Einrichtung

- [SVWS-Tools installieren](/administration/installation/svws-tools) und aufrufen.
- Auf jedem Arbeitsplatz eine Verknüpfung zu SchILD-NRW 3 (z. B. `P:\SchILD-NRW3\SchILD30.exe`) und ein Browser-Lesezeichen zu `https://servername/app/start` bereitstellen.
- Anmeldung in SchILD-NRW 3 und im SVWS-Client, den Lernabschnitt und ausgewählte Schülerdaten kontrollieren.
- Typische Schulprozesse, Reports, Dokumente, Berechtigungen und ggf. externe Anbindungen testen.
- Datensicherung und Rücksicherung prüfen; die Versionen und technischen Zugänge sicher dokumentieren.
- Die Umgebung erst nach gemeinsamer Abnahme durch Schule und IT produktiv freigeben.

### Optional: Fernwartung

Wenn die Schule und IT eine zugelassene Fernwartungslösung nutzen, kann [TeamViewer QuickSupport](https://www.teamviewer.com/de/solutions/use-cases/quicksupport/) zur Unterstützung durch die Fachberatung bereitgestellt werden. Für die SchILD-Integration wird die Datei `TeamViewerQS.exe` im Unterordner `OnlineSupport` des SchILD-Programmverzeichnisses abgelegt; das entsprechende Symbol erscheint unter **Verwaltung**. Eine Fernwartung darf nur nach Freigabe und durch berechtigte Personen erfolgen.
