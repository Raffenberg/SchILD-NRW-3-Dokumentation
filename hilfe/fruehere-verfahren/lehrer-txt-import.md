---
title: "Früherer Import von Lehrerdaten aus Lehrer.txt"
---

# Früherer Import von Lehrerdaten aus Lehrer.txt

Dieser Artikel beschreibt den früheren Import von Lehrerdaten aus einer durch **ASDPC** erzeugten Datei mit Abteilungsdaten. Der dafür vorgesehene Schalter wurde aus der Lehrkräfteverwaltung entfernt.

Für den aktuellen Datenaustausch verwenden Sie die [SchILD-NRW-Schnittstelle](/schild3/import-export-statistik/schnittstelle-schild-vorbemerkungen). Die Felder der Datei `Lehrkraefte.dat` sind in der [Schnittstellenbeschreibung](/schild3/import-export-statistik/schnittstellenbeschreibung#lehrkraefte-dat) erläutert.

## Früherer Importweg

Nach der damaligen Wiki-Beschreibung konnten die Grunddaten der Lehrkräfte – etwa Kürzel, Name und Adresse – alternativ zur Datei `Lehrkraefte.dat` aus einer ASDPC-Datei mit Abteilungsdaten übernommen werden.

In der Lehrkräfteverwaltung gab es dafür den Schalter **Daten importieren aus „Lehrer.txt“**.

## Reihenfolge beim Datenaustausch

Wurde dieser Importweg verwendet, konnte die Datei `Lehrkraefte.dat` entfallen. Der Import der Abteilungsdaten musste dann **vor den übrigen Importen** erfolgen, damit die benötigten Lehrkräfte bereits vorhanden waren.

Diese Beschreibung dient der Einordnung früherer Datenübernahmen. Der damalige Schalter steht für den aktuellen Arbeitsablauf nicht mehr zur Verfügung.
