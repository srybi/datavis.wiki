[[_TOC_]]

## Themes

> IDs der Themes: Prefix 'T\_' Aufsteigend Nummeriert

| ID | Name | Quelle |
|----|------|--------|
| T_1 | Anzeigen der Antenne und Feldstärke in AR | Kunde |
| T_2 | Integration der Daten in die App (Auswahl durch User oder automatisiert) | Team |
| T_3 | Interpretation der Daten | Team |
| T_4 | Interaktionen zwischen Antenne und Feldstärke | Team |
| T_5 | Anzeige der Daten über Antenne und Feldstärke | Kunde |

## User Stories

> **IDs der User Stories:** <br>
> - Prefix 'US\_'
> - Erste Ziffer entspricht Nummer des zugehörigen Epics
> - Ziffern 2 und 3 sind aufsteigend nummeriert

> **Komplexität:** <br>Kleidergrößen(XS bis XXL)

> **Priorität:** <br>M/S/C/W - MoSCoW (Must have, Should have, Could have, Won't have)

> **Mögliche [Personas](./Personas) der Beschreibungen:** <br> Präsenter, Kunde, Vorbereiter, Nutzer (= Präsenter oder Kunde)

### Theme 1

| ID | Name | Beschreibung | Komplexität | Priorität | Quelle | Akzeptanzkriterien |
|----|------|--------------|-------------|-----------|--------|--------------------|
| US_101 | Positionierung der Antenne im Raum | Als Nutzer will ich das Modell der Antenne frei im Raum platzieren können, um verschiedene Sichtweisen auf die Antenne zu haben. | S | M | Tobias Mann | - Nutzer kann die ebene Fläche auf der das Objekt platziert wird vorher frei wählen. <br> - Nutzer kann die Position der Antenne aendern. |
| US_110 | Feld als Sphere anzeigen |  | S | M |  |  |
| US_111 | Feld mit Farbe anzeigen |  | S | M |  |  |
| US_108 | Kombinierte Darstellung von Antenne und Feldstärke | Als Nutzer will ich, dass die Antenne und die Feldstärke kombiniert (kombinierte 3D Modelle) dargestellt werden. | M | M | Phillip Gentner | - Leicht transparente Darstellung des Feldes, sodass die Antenne sichtbar bleibt <br>- Die Antenne dient als Ankerpunkt für die Feldstärke |

### Theme 2

| ID | Name | Beschreibung | Komplexität | Priorität | Quelle | Akzeptanzkriterien |
|----|------|--------------|-------------|-----------|--------|--------------------|
| US_201 | Hochladen von Rohdaten | Als Vorbereiter will ich Rohdaten in die App hochladen, um diese visuell darzustellen. | S | M | Tobias Mann | - Der Nutzer kann Dateien die auf dem Speicher des Smartphones liegen auswählen <br> - Es werden nur bestimmte Dateiformate zugelassen (.stp, .ffs) <br> - Der Nutzer kann mehrere Dateien auf einmal auswählen <br> - Die App speichert den Pfad zu diesen Dateien um sie übersetzen zu können <br> - Es gibt die Möglichkeit mehrere .ffs Dateien pro Antennenmodell hochzuladen. |


### Theme 3

| ID | Name | Beschreibung | Komplexität | Priorität | Quelle | Akzeptanzkriterien |
|----|------|--------------|-------------|-----------|--------|--------------------|
| US_305 | Interpretation der .ffs Dateien lin Darstellung | Als Vorbereiter will ich, dass die .ffs Dateien interpretiert werden, um die Feldstärken darstellen zu können. | XL | M | Team | - .ffs Datein müssen aus dem lokalen Speicher auswählbar sein. <br> - Die App muss die .ffs Datein direkt in eine Darstellbare Form konvertieren können. |

### Theme 4

| ID | Name | Beschreibung | Komplexität | Priorität | Quelle | Akzeptanzkriterien |
|----|------|--------------|-------------|-----------|--------|--------------------|
| US_404 | Skalierung der Feldstärke | Als Nutzer will ich, dass die Darstellung der Feldstärke angemessen groß (im Vergleich zur Realgröße) ist, um jederzeit einen ganzheitlichen Überblick über die Feldstärke zu haben. | S | M | Phillip Gentner | - (Optional) Beim initialen Laden deckt die angezeigt Feldstärke den gesamten Bildschrim ab <br> - Entfernt/Nähert sich der Nutzter von der dargestellten Antenne, wird die dargestellte Feldstärke kleiner/größer. |



# Roadmap

## 1. Sprint
###  Gerüst und Aufbau

 - US_101 (Anzeigen der Antenne)
 - US_110 (Sphären)
 - US_201 (Hochladen der Daten)
 - US_108 (Kombinierte Darstellung)
## 2. Sprint
### Logik und Umgang mit .ffs Dateien

- US_305 (Interpretation ffs)
- US_111 (Farbliche Darstellung)

## 3. Sprint
### Usability und Interaktion

- US_404

## 4. Sprint
### Extras und Overhead