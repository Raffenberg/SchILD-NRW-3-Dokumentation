---
title: "Admin.ini für SchILD-NRW 3 konfigurieren"
---

# Admin.ini für SchILD-NRW 3 konfigurieren

Die Datei `Admin.ini` befindet sich im SchILD-NRW-3-Installationsverzeichnis. Administratorinnen und Administratoren legen hier zentrale Voreinstellungen fest. Sichern Sie die Datei, bevor Sie Änderungen vornehmen. Bei einer zentralen Installation benötigen Anwender lediglich Leserechte.

Öffnen und bearbeiten Sie die Datei mit einem Texteditor.

## Parameter

Folgende Parameter können hinterlegt werden:

```ini
[Administration]
GroupDir={Pfad zum SVWS-Arbeitsverzeichnis}
```

```ini
[Email]
MaxEmails={max. Anzahl Empfänger}
```

```ini
[Email]
SMTPServer=
SMTPPort=
SMTPLogin={0 oder 1; bei 1 wird ein explizites Login verwendet. Die Benutzer müssen dann ihre Zugangsdaten in SchILD-NRW 3 hinterlegen.}
SMTPSSL={0 oder 1}
SMTPStartTLS={0 oder 1}
```

## Erläuterung

### GroupDir

Die Pfadangabe zum SVWS-Arbeitsverzeichnis muss für den Zugriff auf Verbindungsdateien (Connections) und Reports zwingend angegeben werden. Der Eintrag wird während des Installationsprozesses von SchILD-NRW 3 automatisch vorgenommen.

Es können alle von Windows unterstützten Pfadangaben verwendet werden. Hierzu gehören auch UNC-Pfade.

### KeepConnectionAlive

Energiesparmodi können die Verbindung zwischen dem Arbeitsplatzrechner und dem Server unterbrechen. Mit diesem Parameter kann SchILD-NRW 3 regelmäßig ein Verbindungssignal (Ping) an den Server senden, um die Verbindung aufrechtzuerhalten.

### MaxE-Mails

Die meisten E-Mail-Provider beschränken die Anzahl der Empfänger pro E-Mail in den Feldern `An`, `Cc` und `Bcc`.

Hier können Sie die maximale Anzahl von Empfängern pro E-Mail hinterlegen. Überschreitet die Anzahl der Empfänger einer SchILD-NRW 3-Massen-E-Mail diesen Wert, teilt SchILD-NRW 3 die Empfänger automatisch auf mehrere E-Mails auf.

### SMTP-Angaben

SMTPServer, SMTPPort, SMTPLogin, SMTPSSL, SMTPStartTLS

Anstatt die SMTP-Einstellungen in den globalen Einstellungen von SchILD-NRW 3 vorzunehmen, können diese Angaben zentral über die Datei *Admin.ini* bereitgestellt werden.

Dies kann beispielsweise sinnvoll sein, wenn ein Schulträger oder kommunaler IT-Dienstleister einen gemeinsamen E-Mail-Provider für mehrere Schulen zur Verfügung stellt.

::: tip Eigenes SVWS-Arbeitsverzeichnis ohne Admin.ini setzen
Sie können auch SchILD-NRW 3 mit einem Parameter starten, um ein zu verwendendes SVWS-Arbeitsverzeichnis zu setzen. Hierbei wird die Angabe zum Arbeitsverzeichnis aus der Admin.ini übersteuert. Starten Sie `SchILD30.exe -GROUPDIR:S:\Anderes-SVWS-Arbeitsverzeichnis` hierzu.
:::

Zur Einstellung der Verbindungs-Pings siehe auch [Datenbankverbindung aufrechterhalten](/administration/datenbanken/datenbankverbindung-durch-automatische-pings-am-leben-erhalten-tutorial).
