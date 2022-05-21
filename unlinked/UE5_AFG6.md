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

## LS

> LS: **US_305 neue Akzeptanzkriterien**
> - Die App erkennt die Anzahl der beschriebenen Frequenzen automatisch
> - Die App erkennt den Start der Koordinaten automatisch
> 
> **US_302 als Epic**, weil mir noch unklar ist wie wir ein 3d modell abspeichern wollen(und was ist gemeint? Nur generierte Antenne, oder Antenne + Feldstärke)? Und wenn ja ist das nicht trivial - Datei generieren, abspeichern, Eintrag in DB... 
> 
> **US_304 als Epic**

>LS: Neue Userstory

| ID | Name | Beschreibung | Komplexität | Priorität | SP | Quelle | Akzeptanzkriterien |
|----|------|--------------|-------------|-----------|----|--------|--------------------|
| US_504 | Import der Metadaten | Als Vorbereiter will ich die Metadaten der Antenne und Felstärke in die App importieren können, um | M | S | 5 | ? | - Das akzeptierte Dateiformat ist .json <br> - Es existiert ein Datenmodell das zur Strutuk der .json datei passt <br> - Es gibt die Möglichkeit eine Template Datei herunterzuladen |

> LS: Neue Userstory: Interpretation der gesamten .ffs Dateien direkt beim Datenimport <br>
> -> danach atomare Feldstaerke in SQL DB speichern <br>
> Vorteil: Kein Zugriff auf die Datei bei jeder Änderung der Frequenz/Tilt über Slider <br>
> Nachteil: Extrem viele Datensaetze. Beispiel: aktuelle ffs Dateien(Synth ...): <br>
> ** 3 Tilts, 11 Frequenzen, 65k samples => ca. 1.5Mio Datensätze **




