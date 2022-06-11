[[_TOC_]]

## Disclaimer
Die Liste der folgenden Anforderung sind in der Regel nie vollständig fertig, da wir im Laufe des Projektes bzw. besonders im Laufe der Entwicklung sicherlich einiges anpassen müssen. Alle Anpassungen werden jedoch in einem der Jourfixe genauer erläutert.
## Themes

> IDs der Themes: Prefix 'T\_' Aufsteigend Nummeriert

| ID | Name | Quelle |
|----|------|--------|
| T_1 | Anzeigen der Antenne und Feldstärke in AR | Kunde |
| T_2 | Integration der Daten in die App (Auswahl durch User oder automatisiert) | Team |
| T_3 | Interpretation der Daten | Team |
| T_4 | Interaktionen zwischen Antenne und Feldstärke | Team |
| T_5 | Anzeige der Daten über Antenne und Feldstärke | Kunde |
| T_6 | Management von Antennen und deren Feldstärken | Kunde |

## User Stories

> **Beschluss 23.05.2022:** <br>
> Details der User Stories nur noch in den Issues pflegen um eine "Single Source Of Truth" zu garantieren und und die Hemmschwelle zu senken den Product Backlog zu pflegen

> **IDs der User Stories:** <br>
> - Prefix 'US\_'
> - Erste Ziffer entspricht Nummer des zugehörigen Epics
> - Ziffern 2 und 3 sind aufsteigend nummeriert

> **Komplexität:** <br>Kleidergrößen(XS bis XXL)

> **Priorität:** <br>M/S/C/W - MoSCoW (Must have, Should have, Could have, Won't have)

> **Storyoints:**
> - Je nach Aufwand wurden Storypoints (SP) nach Fibonacci (1, 2, 3, 5, 8, 13) vergeben.
> - Als Mittelwert dient die US_101
> - **Komplexität != Aufwand**, da eine US mit geringer Komplexität, trotzt dem einen hohen Aufwand benötigen kann.

> **Mögliche [Personas](./Personas) der Beschreibungen:** <br> Präsenter, Kunde, Vorbereiter, Nutzer (= Präsenter oder Kunde)

### Theme 1

| ID | Name | 
|----|------|
| [US_101](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/9) | Positionierung der Antenne im Raum |
| [US_109](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/33) | Positionierung der Antenne an der Wand | 
| [US_110](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/34) | Feldstärke als Schar von Sphären anzeigen | 
| [US_112](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/36) | Feldstärke als "verformter" Globus anzeigen | 
| [US_113](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/37) | Farbliche Darstellung von Sphären | 
| [US_114](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/38) | Farbliche Darstellung von Vektorpfeilen | 
| [US_115](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/39) | Farbliche Darstellung von Globen | 
| [US_107](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/16) | Gleichzeitige Darstellung mehrerer Antennen und Feldstärken | 
| [US_108](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/21) | Kombinierte Darstellung von Antenne und Feldstärke |

### Theme 2


| ID | Name |
|----|------|
| [US_201](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/12) | Hochladen von Rohdaten |
| [US_202](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/13) | Nutzung ohne Rohdaten |
| [US_204](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/15) | Beschreibung der .ffs Datei |


### Theme 3

| ID | Name |
|----|------|
| [US_302](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/17) | Speicherung der interpretierten Polarkoordinaten |
| [US_305](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/19) | Interpretation der .ffs Dateien in linearer Darstellung |
| [US_306](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/11) | Interpretation der .ffs Dateien in logaritmischer Darstellung  |

### Theme 4

| ID | Name |
|----|------|
| [US_401](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/20) | Deaktivierbarkeit der Feldstärke | 
| [US_404](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/22) | Skalierung der Feldstärke |
| [US_405](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/23)  | Logarithmische und Lineare Darstellung |
| [US_406](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/14) |  Auswahl der Feldstärke anhand der Frequenz | 
| [US_407](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/10) | Auswahl der Feldstärke anhand des Tilts | 


### Theme 5

| ID | Name | 
|----|------|
| [US_501](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/24) | Anweisungen in der App | 
| [US_503](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/26) | Essenzielle Daten von Antenne und Feldstärke | Als Nutzer will ich den Antennennamen, den Tilt und die Frequenz sehen, um die Antenne und deren Feldstärke identifizieren zu können. | M | M | 5 | Team | - Der Antennenname wird aus dem Dateiname der .ffs Datei ausgelesen <br> - Der Tilt wird aus dem Dateinamen ausgelesen. <br> - Die Frequenz wird aus der Struktur der .ffs Datei und aus den Metadaten CSV Datein ausgelesen <br>  - Die App kann Name, Frequenz und Tilt der gerade angezeigte Antenne und Feldstärke anzeigen <br> - Die KPIs ändern sich abhänging von der dargestellten Feldstärke <br> - Die KPIs werden in der Datenbank persistiert|
| [US_504](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/68) | Wichtige Daten von Antenne und Feldstärke | Als Nutzer will ich den Gain, die Directivity und den HPBW sehen, um die Effektivität der Antenne und deren Feldstärke beurteilen zu können. | L | S | 5 | Team | - Die App kann Gain, Frequenz und Tilt der gerade angezeigte Antenne und Feldstärke anzeigen <br> - Die KPIs werden aus den Metadaten CSV Dateien ausgelesen <br> - Die KPIs ändern sich abhänging von der dargestellten Feldstärke <br> - Die KPIs werden in der Datenbank persistiert|
| [US_505](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/69) | Optionale Daten von Antenne und Feldstärke | Als Nutzer will ich sämtliche KPIs sehen, um die Effektivität der Antenne und deren Feldstärke beurteilen zu können. | L | C | 5 | Team | - Die App kann beliebig viele und auch unbekannte Metadaten aus der Schar an CSV Dateien extrahieren <br> - Die KPIs ändern sich abhänging von der dargestellten Feldstärke <br> - Die KPIs werden in der Datenbank persistiert|
| [US_506](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/15) | Visualisierung HHPBW |
| [US_506](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/15) | Visualisierung Squint |

### Theme 6

| ID | Name |
|----|------|
| [US_601](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/60) | Löschen einzelner Antennen und Feldstärken | Als Vorbereiter will ich in der Startansicht einzelne Antennen oder Feldstärken löschen um die App für den Präsenter vorzubereiten | S | S | 1 | Team | - Antennen und Feldstärken sind einzeln löschbar <br> - Beim Löschen, der Antennen und Feldstärken werden die Einträge der interpretierten Feldstärken gelöscht |
| [US_602](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/61) | Löschen aller Antennen und deren Feldstärken | Als Vorbereiter will ich in der Startansicht alle Antennen und deren Feldstärken auf einmal löschen können, um die App in den Ausgangszustand zu bringen | S | S | 2 | Team | - Es ist ein Clear Button vorhanden.<br> - Beim Klick auf den Clear Button werden sämtliche Einträge der Datenbank gelöscht <br>  |
| [US_603](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/86) | Anzeigen aller gespeicherten Antennen und Feldstärken |

## Nichtfunktionale Anforderungen:

siehe [Qualitätsanforderungen](Qualitaetsanforderungen.md)

## Definition Of Ready
- Jeder Entwickler versteht die Userstory
- Die Userstory ist nach Komplexität abgeschätzt
- Die Userstory hat nicht mehr als 13 Storypoints
- Zur Userstory wurden Akzeptanzkriterien definiert, die die Userstory testbar machen
- Die Akzeptanzkriterien sind so definert, dass kein Interpretationsspielraum für die jeweilige Erfüllung entsteht. 
- Eventuelle Einschränkungen oder Hindernisse wurden ausgeschlossen

## Definition of Done
- Build Prozess funktioniert ohne Error
- Die Applikation kann ohne Error Deployed werden. (Explor. Test)
- Alle Akzeptanzkriterien sind erfüllt
- Relevante Tests sind grün
- Spielregeln wurden eingehalten
- Ein zweiter Entwickler bestätigt die Richtigkeit des geschriebenen Codes (Merge Request)