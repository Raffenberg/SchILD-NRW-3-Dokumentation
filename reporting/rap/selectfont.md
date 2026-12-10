---
title: "Selectfont"
---

# Selectfont

## Beschreibung

```pascal
function Selectfont(const Default: String): String;
```

Dialog, um aus der Liste der im System registrierten Zeichensätze einen bestimmten Zeichensatz auszuwählen

## Parameter

| Parameter | Bedeutung                        |
|-----------|----------------------------------|
| `Default` | Standardwert für den Zeichensatz |

## Rückgabewert

Gewählter Zeichensatz

## Beispiel

```pascal
procedure ReportOnStartFirstPass;
var
  NewFont : String;
begin
  NewFont:=Selectfont('Tahoma');
  Setfont(Report,NewFont);
end;
```

**Zurück zu [RAP-Funktionen](/reporting/rap)**
