---
title: "Faechervorbelegen"
---

# Faechervorbelegen

## Beschreibung

```pascal
procedure Faechervorbelegen;
```

Erzeugt die Kopfzeile einer tabellarischen Leistungsübersicht. Dazu liest die Prozedur die Leistungsdaten aller ausgewählten Schülerinnen und Schüler im gewählten Lernabschnitt und stellt die vorkommenden Fächer in einer internen Tabelle zusammen. Verwenden Sie den Aufruf nur, wenn Sie eine gemeinsame Übersicht über diese Personen und ihre Fächer benötigen. Für andere Ausgaben ist dieser zusätzliche Leseschritt nicht nötig.

**Nach der Darstellung der Tabelle muss unbedingt die Prozedur `ResetFaechervorbelegung` aufgerufen werden!**

**Zurück zu [RAP-Funktionen](/reporting/rap)**
