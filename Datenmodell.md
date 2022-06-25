
> Hier genannte Fachbegriffe werden hinsichtlich ihrer fachlichen Bedeutung im [Glossar](Glossar) genauer ausgeführt.

[[_TOC_]]


## Technisches Datenmodell


Eine .ffs Datei enthält einen Tilt und 1-n Frequenzen.

**Atomic Fields** bilden ein Feld, welches aus einem Tilt und einer Frequenz besteht.

**Antennen** können Atomic Fields und Metadaten zugeordnet werden.

Für jedes Feld kann es **Metadaten** geben die das Feld näher beschreiben. Es erfolgt keine direkte Zuordnung um große Redundanz zu vermeiden.

**Antenna Fields** sind eine Hilfs-Entity zur Anzeige der zugeordneten Daten.


![Datenmodell](resources/diagrams/DM_UeberblickNEW.drawio.png)


### Antenna
| Attribute | Attribute Type | Description |
| -------- | --------- | -------- |
| Uri | String | File path |
| Filename | String | File name |
| Description | String | Display name in the App |


### Atomic Field
| Attribute | Attribute Type | Description |
| -------- | --------- | -------- |
| Tilt | Double | Single Value that defines the field |
| Frequency | Double | Single Value that defines the field |
| InterpretationMode | InterpretationMode | Either Log or Linear Calculation of the Coordinates |
| Spheres | List\<Sphere> | List of calculated Coordinates |
| MaxIntensity | double | Maximum Value of calculated Intensities |


### Metadata
| Attribute | Attribute Type | Description |
| -------- | --------- | -------- |
| Tilt | Double | Single Value to match to the atomic field |
| Frequency | Double | Single Value to match to the atomic field |
| Value | String | String value read from the file |
| Value | String | String value of the individual metadata |
| Type | String | Type of the metadata - see [Data](Data) for a list of possible types |


| Class | elemental Datatype | Comment |
| -------- | --------- | -------- |
| Sphere | 4 doubles | Contains 3 Coordinates (x,y,z) and the calculated Intensity |


## State diagram - Far Field Source

.ffs files are read and cartesian coordinates are calculated from the individual lines of the fields.

That data is persisted into the database to be read when needed in the AR Activity. At the same time the AR Activity builds colored Spheres to display. 

The coordinates are matched with the spheres and are mapped onto an Anchor node. This leads to the Field being rendered in AR.

![Zustandsdiagramm](resources/diagrams/DM_ZustandsdiagrammNEW.drawio.png)

<br>

___

# OLD

Überblicksdiagramm:

![Überblicksdiagramm](resources/diagrams/DM_Uerberblicksdiagramm.drawio.png)



### Feldstärke

| Attribut | Attributtyp | Beschreibung |
| -------- | --------- | -------- |
| Feld_ID | ID | Automatisch generierter Wert |
| Datei | .ffs Datei | Dateipfad der .ffs Datei |
| Messwerte | Liste an .ffs Zeilen | siehe [Beispieldatensätze](Sample-Calculation.md#beispielsdatensatz-aus-einer-ffs-datei)|
| kartesische Koordinaten | Eine Menge an Punkten im 3D Raum | Wird aus den Messwerten berechnet |
| Intensitäten | Eine Menge an Skalaren | Aus Messwerten berechneter Skalar<br>Gibt die Stärke der Verformung und/oder Einfärbung der Koordinaten an|
| Frequenz | Hertz | Einzelner, der Feldstärke zugeordneter Wert |
| Tilt | Winkel | Einzelner, der Feldstärke zugeordneter Wert  |
| HPBW | Winkel | Aus Messwerten berechneter Winkel |
| Gain | Skalar | Aus Messwerten berechneter Wert |
| RAS-Metadaten | Tripel von Watt | Aus .ffs Datei übernommene Daten; <br> Radiated, Accepted, Stimulated Power; <br> gemessen jeweils in Watt|

### Antenne

| Attribut | Attributtyp | Beschreibung |
| -------- | --------- | -------- |
| Datei | ID | Dateipfad der Antenne; <br> Muss entweder mit `.stp` oder `.glp` enden. |
| Modellbezeichnung | String | alphanumerisch |

## Datentypverzeichnis
| Name | elementarer Datentyp | Bemerkung |
| -------- | --------- | -------- |
| ID | int | Fachliche Identität |
| .ffs Zeilen | Phi : Double <br> Theta: Double <br> Re(E_Theta): BigDecimal <br> Im(E_Theta): BigDecimal <br> Re(E_Phi): BigDecimal <br> Im(E_Phi): BigDecimal | siehe [Beispieldatensätze](Sample-Calculation.md#beispielsdatensatz-aus-einer-ffs-datei) |
| Punkten im 3D Raum | x : Double <br> y : Double <br> z : Double  | (mögliche Einschränkung tbd) |
| Hertz | BigDecimal | (mögliche Einschränkung tbd) |
| Skalar |  Double | |
| Winkel | Double | [0°; 360°[ |
| Watt | BigDecimal | (mögliche Einschränkung tbd) | 




Feldstärke Zustandsdiagramm:

![Feldstärken_Zustandsdiagramm](resources/diagrams/DM_Zustandsdiagramm_ffs.drawio.png)