---
title: "SVWS-Tools installieren"
---

# SVWS-Tools installieren

Die SVWS-Tools ergänzen den SVWS-Server um Webanwendungen wie SVWS-Konferenz, SVWS-Prognos und SVWS-WebLuPO. Eine Startseite erleichtert den Zugriff auf die installierten Werkzeuge. Ein separater Webserver ist dafür nicht erforderlich.

## Paket herunterladen und entpacken

1. Prüfen Sie die zum SVWS-Server passende Version in den [SVWS-Tools-Releases](https://github.com/SVWS-NRW/SVWS-Tools/releases).
2. Laden Sie `svws-tools-x.x.x.zip` herunter.
3. Legen Sie im SVWS-Arbeitsverzeichnis den Ordner `tools` an und entpacken Sie das ZIP-Paket direkt dorthin. Alternativ verwenden Sie den in der [SVWS-Dokumentation](https://doku.svws-nrw.de/deployment/svws-tools/) vorgesehenen Apps-Ordner.
4. Stellen Sie sicher, dass der SVWS-Dienst Lesezugriff auf den tatsächlichen serverseitigen Ordner hat. Webanwendungsdateien dürfen nur durch die IT geändert werden.

## AppsPath konfigurieren

Sichern Sie vor Änderungen die Serverkonfiguration. Öffnen Sie als Administrator die Datei `C:\ProgramData\SVWS-Server\res\svwsconfig.json` in einem Texteditor. Passen Sie ausschließlich den Eintrag `AppsPath` an den serverseitigen Ordner an, beispielsweise:

```json
"AppsPath": "C:/SVWS-Arbeitsverzeichnis/tools"
```

Der Eintrag muss Bestandteil des bestehenden JSON-Objekts bleiben. Bei Windows-Pfaden mit Backslashes sind im JSON doppelte Backslashes erforderlich. Verwenden Sie nicht den Netzlaufwerksbuchstaben eines Anwenders: Ein Windows-Dienst sieht diesen unter Umständen nicht.

## Dienst neu starten und testen

Starten Sie unter Windows im Taskmanager auf der Seite **Dienste** den Dienst `svws_server_service` neu. Rufen Sie `https://servername/app/start` auf und testen Sie die Links und die jeweiligen Werkzeuge mit einem berechtigten Benutzer. Legen Sie bei Bedarf ein Lesezeichen und eine Desktop-Verknüpfung zur Startseite an.

Ist die Seite nicht erreichbar, kontrollieren Sie `AppsPath`, die Ordnerstruktur und Leserechte des Dienstkontos sowie die Server-Logs. Siehe [Updates und Logs](/administration/installation/updates-und-logs).

Bei Aktualisierung der Tools sichern Sie zunächst den bisherigen Ordner, ersetzen die Paketdateien und starten den Dienst erneut. Entnehmen Sie besondere Anforderungen den jeweiligen Release-Hinweisen.
