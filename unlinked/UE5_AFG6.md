# Anmerkungen für die Überarbeitung von UserStories

Mögl: User Stories:

US: Ich will sowohl .txt als auch .ffs Dateien reinladen können

US: ich will eine (einzelne) Antenne auswählen können um sie zu manipulieren

US: Ich will die Liste der geladenen .ffs Dateien editieren können um es übersichtlicher zu gestalten

- Epic der KPIs neu denken

bsp.: 
    US: Ich will den HPBW aus der .ffs berechnen können (Won't have)




[US_201](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/12) | Hochladen von Rohdaten | Als Vorbereiter will ich Rohdaten in die App hochladen, um diese visuell darzustellen. | S | M | 2 | Tobias Mann | 
- Der Nutzer kann Dateien die auf dem Speicher des Smartphones liegen auswählen 
- Es werden nur bestimmte Dateiformate zugelassen (.stp, .ffs) 
- Der Nutzer kann mehrere Dateien auf einmal auswählen
- Die App speichert den Pfad zu diesen Dateien um sie übersetzen zu können 
- Es gibt die Möglichkeit mehrere .ffs Dateien pro Antennenmodell hochzuladen. |


--> Anpassen auf .zip Datei oder Ordner?
    Entwender .json aus den .csv bauen oder direkt .csvs einlesen

[US_503](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/26) & E_1 | Perfomance Indikatoren | Als Nutzer will ich die KPIs: Gauge Länge, Winkel, Peak und den Gain sehen, um die Effektivität der Antenne und deren Feldstärke beurteilen zu können. 
- Die App kann KPIs der gerade angezeigten Feldstärke anzeigen 
- Die KPIs ändern sich abhänging von der dargestellten Feldstärke (Änderung der Frequenz) 
- Die KPIs werden je nach Qualität eingefärbt 
- Die KPIs können ein- und ausgeblendet werden 

-> Aufteilen KPIs

Notwendig: Antennenname, Tilt, Frequency
Wichtig: Gain, Directivity, HPBW
Optional: Nullfill, Phi/Theta max, ... siehe Glossar



