[[_TOC_]]
## APK

[Download APK Sprint 1](apks/Sprint2.apk)

## Zeitraum
23.05.2022 - 30.05.2022

## Plan

### Roadmap
- Umsetzung der Farfield Source DataLogik in der Applikation.
  - Einlesen der Datei
  - Unterscheidung verschiedener Feldstärken und Antennentilts
  - Berechnung der Farfield Vektor Komponenten sowie der Polarisation


### Sprint Planning

| ID | Name | Priority | Story Points |
|----|------|------|------|
|US_302|Speicherung der interpretierten Polarkoordinaten|S|2|
|US_404|Skalierung der Felstärke|C|5|
|US_405|Logarithmische und Lineare Darstellung|C|1|
|US_406|Auswahl der Feldstärke anhand der Frequenz|S|5|
|US_501|Anweisungen in der App|S|1|
|US_502|Basisdaten von Antenne und Feldstärke|M|21|


**Velocity (Summe der SP): 38** 

## Ist

| ID | Name | Ist Status |
|----|------|------------|
|US_113|Farbliche Darstellung von Sphären|Closed|
|US_302|Speicherung der interpretierten Polarkoordinaten|Closed|
|US_305|Interpretation der .ffs Dateien in linearer Darstellung|Closed|
|US_404|Skalierung der Felstärke|Ongoing|
|US_405|Logarithmische und Lineare Darstellung|Closed|
|US_406|Auswahl der Feldstärke anhand der Frequenz|Closed|
|US_501|Anweisungen in der App|Closed|
|US_502|Basisdaten von Antenne und Feldstärke|obsolete >> US_503|
|US_503|Essentielle Daten von Antenne und Feldstärke|Closed|

## Erkenntnisse
- Negativ Werte nach dem Logaritmus können gelöscht werden. 
- Datenbank: RoomDB, benötigt eigene Funktionen für Main und Background Threads.  
