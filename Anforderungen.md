# Anforderungen

## Epics

> IDs der Epics: Prefix 'E\_' Aufsteigend Nummeriert | ID | Name | Quelle | |----|------|--------| | E_1 | Anzeigen der Antenne und Feldstärke in AR | Kunde | | E_2 | Integration der Daten in die App (Auswahl durch User oder automatisiert) | Kunde | | E_3 | Übersetzung der Daten in anzeigbares Format | Kunde | | E_4 | Kombinierte (interaktive) Darstellung der Antenne und Feldstärke | Samuel Kern (Team) |

## User Stories

> IDs der User Stories:
>
> - Prefix 'US\_'
> - Erste Ziffer entspricht Nummer des zugehörigen Epics
> - Ziffern 2 und 3 sind aufsteigend nummeriert

> Komplexität: Kleidergrößen(XS bis XXL)

Priorität: M/S/C/W - MoSCoW (Must have, Should have, Could have, Won't have)

| ID | Name | Beschreibung | Komplexität | Priorität | Quelle | Akzeptanzkriterien | |----|------|--------------|-------------|-----------|--------|--------------------| | US_101 | Freie Positionierung der Antenne im Raum | Als Nutzer will ich das Modell der Antenne frei im Raum platzieren können, um verschiedene Sichtweisen auf die Antenne zu haben. | S | M | Kunde(Tobias Mann) | - Nutzer kann die ebene Fläche auf der das Objekt platziert wird vorher frei wählen. | | US_102 | Änderung der Position der Antenne im Raum | Als Nutzer will ich die Position der Antenne im Raum ändern können, um verschiedene Sichtweisen direkt zu vergleichen. | S | S | | - Nutzer kann die Position der Antenne ändern. | | US_103 | Anweisungen in der App | Als Nutzer will ich Anweisung/Hinweis erhalten, um zu wissen wie die Applikation bedient werden muss. | S | S | | - Es gibt eine Hilfe Funktion, die den Nutzer bei der Bedienung der App unterstützt. \\

> - Zum jedem wesentlichen Interaktionselement existiert ein Tooltip \
>   \- | | US_104 | Basisdaten von Antenne und Feldstärke | Als Nutzer will ich Daten über die Objekte angezeigt bekommen, um bei Bedarf schnell Informationen zu den angezeigten Objekten zu erhalten. | M | S | | - Es ist ein Info Icon vorhanden. \
>   \- Beim Klick auf das Info Icon werden dem Nutzer Daten über die aktuell angezeigte Antenne sowie Feldstärke angezeigt \
>   \- Duale Darstellung von Feldstärke und Metadaten \
>   \- Es werden Daten wie: Modell der Antenne, Sendeleistung, Frequenz, etc. angezeigt. | | US_105 | Farbliche Darstellung der Feldstärke | Als Nutzer will ich die Signalstärke farblich dargestellt bekommen, um die Feldstärke besser zu verstehen. | M | M | | - Die Darstellung der Feldstärke ist farblich \
>   \- Die Farbe ändert sich mit der Abnahme der Feldstärke \
>   \- (Optional) Der Nutzer kann auf einen Modus für starken Kontrast umschalten | | US_106 | Form der Visualisierung der Feldstärken | Als Nutzer will ich die Signalstärke im Raum als (Koordinaten-)Punkt und als Schleier angezeigt bekommen, um ein tieferes Verständnis der Feldstärke zu erreichen. | XL | M | | - Der Nutzer kann wechseln zwischen der Darstellung als Schleier oder Punkt \
>   \- (Optional) Der Nutzer kann sowohl Schleier- aus auch Punktdarstellung gleichzeitig anzeigen \
>   \- Die Punkte werden als Vektorpfeile dargestellt | | US_201 | Hochladen von Rohdaten | Als Simulationsingenieur will ich Rohdaten in die App hochladen, um diese visuell darzustellen. | S | M | | - Der Nutzer kann Dateien die auf dem Speicher des Smartphones liegen auswählen \
>   \- Es werden nur bestimmte Dateiformate zugelassen (.stp, .ffs) \
>   \- Der Nutzer kann mehrere Dateien auf einmal auswählen \
>   \- Die App speichert den Pfad zu diesen Dateien um sie übersetzen zu können | | US_202 | Nutzung ohne Rohdaten | Als Kunde will ich keine Rohdaten in die App hochladen müssen, um die App zu benutzen. | S | C | | - Die App bietet eine vordefinierte Auswahl an Antennen und ihren zugeordneten Feldstärken \
>   \- Der Nutzer kann seine Auswahl treffen und die Antenne zusammen mit ihrer Feldstärke betrachten | | US_203 | Mehrere Feldstärken pro Antenne | Als Nutzer will ich zu einer Antenne mehrere zugehörige Feldstärken anzeigen können, um verschiedenen Feldstärken einer Antenne visuell zu vergleichen. | M | S | | - Einer Antenne können mehrere .ffs-Datein zugeordnet werden \
>   \- Durch eine Interaktion kann zwischen den verschiedenen Feldstärken gewechselt werden (Slider) | | US_204 | Einstellung von Parametern | Als Nutzer will ich die Parameter, der angezeigten Feldstärke, anpassen, um die Änderung der Feldstärke bei verschiedenen Parametern zu vergleichen. | L-XL | C | | - Die Parameter erscheinen ersten wenn bereits eine Antenne mit ihrer Feldstärke dargestellt ist \
>   \- In der App sind eine begrenzte Auswahl an Parameter zur Verfügung, die durch eine Interaktion angepasst werden können \
>   \- Die Feldstärke der ausgewählten Antenne verändert sich anhand der Interaktion mit den Parametern | | US_205 | Gleichzeitige Darstellung mehrerer Antennen und Felstärken | Als Nutzer will ich mehrere Antennen und ihre zugehörigen Feldstärken gleichzeitig anzeigen, um sie vergleichen zu können. | M | S | | - Wenn eine Antenne bereits platziert wurde, wird dem Nutzer die Möglichkeit geboten eine weitere zu platzieren \
>   \- Es darf die gleiche Antenne mehrmals platziert werden \
>   \- Die Feldstärke und die Antenne dürfen sich überschneiden | | US_301 | Möglichst geringe Abweichung zwischen den Darstellungen | Als Simulationsingenieur will eine annähernde Übereinstimmung der AR-Darstellung, sowie der CST-Darstellung, um Unstimmigkeiten zu vermeiden. | XL | M | | - Zwischen der CST-Darstellung und der Darstellung in der App ist keine starke Abweichung zu erkennen | | US_302 | Speicherung des 3D-Modells | Als Nutzer will ich das generierte 3D Modell abspeichern können, um lange Renderingzeiten zu vermeiden. | S | S | | - Möglichkeit ein 3D Modell abzuspeichern - Möglichkeit ein gespeichertes 3D Modell aus dem lokalen Speicher darzustellen. | | US_303 | Eine Applikation | Als Nutzer will ich nur eine App bedienen müssen, um die Daten zu übersetzen und anzuzeigen. | XL | S | | - Interpretation und Darstellung der .ffs/.step Daten muss in der App passieren. \
>   \- Die App muss aus CST exportierten .ffs Datein umgehen können. (Ein 3D Modell erstellen können) \
>   \- Die App muss mit aus Creo exportierten .step Datein umgehen können. (Ein 3D Modell erstellen können) | | US_304 | Übersetzung der CAD Dateien | Als Nutzer will ich, dass die CAD Dateien übersetzt werden, um die Antennen darstellen zu können. | L | S | | - CAD/.step Datein müssen aus dem lokalen Speicher auswählbar sein. - Die App muss .step Datein direkt in eine Darstellbare Form (.glb) konvertieren können. | | US_305 | Übersetzung der .ffs Dateien | Als Nutzer will ich, dass die .ffs Dateien übersetzt werden, um die Feldstärken darstellen zu können. | XL | M | | - .ffs Datein müssen aus dem lokalen Speicher auswählbar sein. \
>   \- Die App muss die .ffs Datein direkt in eine Darstellbare Form konvertieren können. | | US_401 | Deaktivierbarkeit der Feldstärke | Als Nutzer will ich die Darstellung der Feldstärken an- und ausschalten, um auch die Antenne alleine betrachten zu können. | XS | S | | - Feldstärken über Toggle ein- und ausblendbar | | US_403 | Kombinierte Darstellung von Antenne und Feldstärke | Als Nutzer will ich, dass die Antenne und die Feldstärke kombiniert (kombinierte 3D Modelle) dargestellt werden. | M | M | | - Leicht transparente Darstellung des Feldes, sodass die Antenne sichtbar bleibt \
>   \- Die Antenne dient als Ankerpunkt für die Feldstärke | | US_404 | Skalierung der Feldstärke | Als Nutzer will ich, dass die Darstellung der Feldstärke angemessen groß (im Vergleich zur Realgröße) ist, um jederzeit einen ganzheitlichen Überblick über die Feldstärke zu haben. | S | M | | - (Optional) Beim initialen Laden deckt die angezeigt Feldstärke den gesamten Bildschrim ab \
>   \- Entfernt/Nähert sich der Nutzter von der dargestellten Antenne, wird die dargestellte Feldstärke kleiner/größer. | | US_405 | Logarithmische und Lineare Darstellung | Als Nutzer will ich zwischen einer linearen und logarithmischen Darstellung der Feldstärke wechseln, um die Ausbreitung der Feldstärke in verschiedenen Situationen effektiv darstellen zu können. | L | C | | Unmittelbarer, über Toggle gesteuerter Wechsel zwischen linearer und logarithmischer Darstellung | | US_406 | Perfomance Indikatoren | Als Simulationsingenieur will ich die KPIs: Gauge Länge, Winkel, Peak und den Gain sehen, um die Effektivität der Antenne und deren Feldstärke beurteilen zu können. | L | C | | - Die App kann KPIs der gerade angezeigten Feldstärke anzeigen \
>   \- Die KPIs ändern sich abhänging von der dargestellten Feldstärke (Änderung der Frequenz) \
>   \- Die KPIs werden je nach Qualität eingefärbt \
>   \- Die KPIs können ein- und ausgeblendet werden |