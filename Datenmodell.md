> Alle hiervorkommenden Fachbegriffe werden genauer im [Glossar](Glossar) definiert.

# Überblicksdiagramm

![Überblicksdiagramm](resources/diagrams/DM_Uerberblicksdiagramm.drawio.png)

## Datenmodell
### Feldstärke

| Attribut | Attributtyp | Beschreibung |
| -------- | --------- | -------- |
| Feld_ID | ID | Automatisch generierter Wert |
| Messwerte | Liste an .ffs Zeilen | |
| kartesische Koordinaten | Eine Menge an Punkten im 3D Raum | Wird aus den Messwerten berechnet |
| Intensität | Double | Wird aus den Messwerten berechnet |
| Frequenz | Hertz | Innerhalb der .ffs-Datei definiert |
| Tilt | Winkel | Durch den Dateinamen definiert |
| HPBW | Winkel |  |
| Gain | Double |  |
| RAS-Metadaten | Tripel von Watt | |

### Antenne

| Attribut | Attributtyp | Beschreibung |
| -------- | --------- | -------- |
| Datei | ID | Dateipfad der Antenne; <br> Muss entweder mit `.stp` oder `.glp` enden. |
| Modellbezeichnung | String | alphanumerisch |

## Datentypverzeichnis
| Name | elementarer Datentyp | Bemerkung |
| -------- | --------- | -------- |
| ID | String | Fachliche Identität |
| .ffs Zeilen | Phi : Double <br> Theta: Double <br> Re(E_Theta): BigDecimal <br> Im(E_Theta): BigDecimal <br> Re(E_Phi): BigDecimal <br> Im(E_Phi): BigDecimal | siehe [Beispieldatensätze](Sample-Calculation.md#beispielsdatensatz-aus-einer-ffs-datei) |
| Punkten im 3D Raum | x : Double <br> y : Double <br> z : Double  | (mögliche Einschränkung ?!) |
| Hertz | BigDecimal | (mögliche Einschränkung ?!) |
| Winkel | Double | (mögliche Einschränkung ?!) |
| Watt | BigDecimal | (mögliche Einschränkung ?!) | 


## Zustandsdiagramm
**Feldstärke:**

![Feldstärken_Zustandsdiagramm](resources/diagrams/DM_Zustandsdiagramm_ffs.drawio.png)