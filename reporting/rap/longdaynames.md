---
title: "LongDayNames"
---

# LongDayNames

## Beschreibung

```pascal
function LongDayNames(aTag: Integer): String;
```

## Parameter

| Parameter | Bedeutung                                      |
|-----------|------------------------------------------------|
| `aTag`    | Nr. des Wochentages (1=Sonntag,..., 7=Samstag) |

## Rückgabewert

Langname des Wochentages

## Beispiel

```pascal
Label27.Caption:=LongDayNames(1); //(*Sonntag*)
```

**Zurück zu [RAP-Funktionen](/reporting/rap)**
