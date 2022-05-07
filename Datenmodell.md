
> Hier genannte Fachbegriffe werden hinsichtlich ihrer fachlichen Bedeutung im [Glossar](Glossar.md) genauer ausgeführt.

[[_TOC_]]

# Überblicksdiagramm

![Überblicksdiagramm](resources/diagrams/DM_Uerberblicksdiagramm.drawio.png)

## Datenmodell
### Feldstärke

| Attribut | Attributtyp | Beschreibung |
| -------- | --------- | -------- |
| Feld_ID | ID | Automatisch generierter Wert |
| Messwerte | Liste an .ffs Zeilen | siehe [Beispieldatensätze](Sample-Calculation.md#beispielsdatensatz-aus-einer-ffs-datei)|
| kartesische Koordinaten | Eine Menge an Punkten im 3D Raum | Wird aus den Messwerten berechnet |
<<<<<<< HEAD
| Intensität | Double | Wird aus den Messwerten berechnet |
| Frequenz | Hertz | Innerhalb der .ffs-Datei definiert |
| Tilt | Winkel | Durch den Dateinamen definiert |
| HPBW | Winkel |  |
| Gain | Double |  |
| RAS-Metadaten | Tripel von Watt | |
=======
| Intensität | Eine Menge an Skalaren | Aus Messwerten berechneter Skalar zur Einfärbung der Koordinaten|
| Frequenz | Hertz | Einzelner, der Feldstärke zugeordneter Wert |
| Tilt | Winkel | Einzelner, der Feldstärke zugeordneter Wert  |
| HPBW | Winkel | Aus Messwerten berechneter Winkel |
| Gain | Double | Aus Messwerten berechneter Wert |
| RAS-Metadaten | Tripel von Watt | Aus .ffs Datei übernommene Daten; <br> Radiated, Accepted, Stimulated Power; <br> gemessen jeweils in Watt|
>>>>>>> f66e5423f9755d9526838a4ce7350b12d9c6463e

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
| Punkten im 3D Raum | x : Double <br> y : Double <br> z : Double  | (mögliche Einschränkung tbd) |
| Hertz | BigDecimal | (mögliche Einschränkung tbd) |
| Winkel | Double | <360° |
| Watt | BigDecimal | (mögliche Einschränkung tbd) | 


## Zustandsdiagramm
**Feldstärke:**

![Feldstärken_Zustandsdiagramm](resources/diagrams/DM_Zustandsdiagramm_ffs.drawio.png)