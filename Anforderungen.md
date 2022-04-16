# Anforderungen

## Epics

> IDs der Epics:
>
> - Prefix 'E\_'
> - Aufsteigend Nummeriert

| ID | Name | Quelle |
|----|------|--------|
| E_1 | Anzeigen der Antenne und Feldstärke in AR | Kunde |
| E_2 | Integration der Daten in die App (Auswahl durch User oder automatisiert) | Kunde |
| E_3 | Übersetzung der Daten in anzeigbares Format | Kunde |
| E_4 | Kombinierte (interaktive) Darstellung der Antenne und Feldstärke | Samuel Kern (Team) |

## User Stories

> IDs der User Stories:
>
> - Prefix 'US\_'
> - Erste Ziffer entspricht Nummer des zugehörigen Epics
> - Ziffern 2 und 3 sind aufsteigend nummeriert


> Komplexität: Kleidergrößen(XS bis XXL)

| ID | Name | Beschreibung | Komplexität | Priorität | Quelle | Akzeptanzkriterien |
|----|------|--------------|-------------|-----------|-----|--------|
| US_101 | Freie Positionierung der Antenne im Raum | Als Nutzer will ich das Modell der Antenne frei im Raum platzieren können, um verschiedene Sichtweisen auf die Antenne zu haben. | S |  | Kunde(Tobias Mann) | - Nutzer kann die ebene Fläche auf der das Objekt platziert wird vorher frei wählen.|
| US_102 | Änderung der Position der Antenne im Raum | Als Nutzer will ich die Position der Antenne im Raum ändern können, um verschiedene Sichtweisen direkt zu vergleichen. | tbd |  |  | - Nutzer kann die Position der Antenne ändern. <br />  |
| US_103 | Anweisungen in der App | Als Nutzer will ich Anweisung/Hinweis erhalten, um zu wissen wie die Applikation bedient werden muss. | tbd |  |  | - Es gibt eine Hilfe Funktion, die den Nutzer bei der Bedienung der App unterstützt. <br /> - Zum jedem wesentlichen Interaktionselement existiert ein Tooltip <br /> -  |
| US_104 | Metadaten von Antenne und Feldstärke | Als Nutzer will ich Daten über die Objekte angezeigt bekommen, um bei Bedarf schnell Informationen zu den angezeigten Objekten zu erhalten. | tbd |  |  |  |
| US_105 | Farbliche Darstellung der Feldstärke | Als Nutzer will ich die Signalstärke farblich dargestellt bekommen, um die Feldstärke besser zu verstehen. | tbd |  |  |  |
| US_106 | Form der Visualisierung der Feldstärken | Als Nutzer will ich die Signalstärke im Raum als Punkt und als Schleier angezeigt bekommen, um ein tieferes Verständnis der Feldstärke zu erreichen. | tbd |  |  |  |
| US_201 | Hochladen von Rohdaten | Als Simulationsingenieur will ich Rohdaten in die App hochladen, um diese visuell darzustellen. | tbd |  |  |  |
| US_202 | Nutzung ohne Rohdaten | Als Kunde will ich keine Rohdaten in die App hochladen müssen, um die App zu benutzen. | tbd |  |  | - Die App bietet eine vordefinierte Auswahl an Antennen <br> - Der Nutzer kann seine Auswahl treffen und die Antenne zusammen mit ihrer Feldstärke betrachten |
| US_203 | Mehrere Feldstärken pro Antenne | Als Nutzer will ich zu einer Antenne mehrere zugehörige Feldstärken anzeigen können, um verschiedenen Feldstärken einer Antenne visuell zu vergleichen. | tbd |  |  | <mark> ? Frequenz ? Log vs Linear ? IDK !? </mark> |
| US_204 | Einstellung von Paramtern | Als Nutzer will ich die Paramter, der angezeigten Feldstärke mithilfe eines Sliders in Echtzeit anpassen, um die Änderung der Feldstärke bei verschiedenen Parametern zu vergleichen. | tbd |  |  | - Die Paramater erscheinen ersten wenn bereits eine Antenne mit ihrer Feldstärke dargestellt ist <br> - In der App sind eine begrenzte Auswahl an Paramater zur Verfügung, die durch eine Interaktion angepasst werden können <br> - Die Feldstärke der ausgewählten Antenne verändert sich anhand der Interaktion mit den Parametern  |
| US_205 | Gleichzeitige Darstellung mehrerer Antennen und Felstärken | Als Nutzer will ich mehrere Antennen und ihre zugehörigen Feldstärken gleichzeitig anzeigen, um sie vergleichen zu können. | tbd |  |  | - Wenn eine Antenne bereits platziert wurde, wird dem Nutzer die Möglichkeit geboten eine weitere zu platzieren <br> - Es darf die gleiche Antenne mehrmals platziert werden <br> - Die platzierten Antennen dürfen sich nicht in ihrere Position überschneiden <br> - Die Feldstärke der Antennen dürfen sich überschneiden <br> - Eine Überschneidung der Feldstärken wird dem Nutzer visuell dargestellt  |
| US_301 | Möglichst geringe Abweichung zwischen den Darstellungen | Als Simulationsingenieur will eine annähernde Übereinstimmung der AR-Darstellung, sowie der CST-Darstellung, um Unstimmigkeiten zu vermeiden. | tbd |  |  |  |
| US_302 | Speicherung des 3D-Modells | Als Nutzer will ich das generierte 3D Modell abspeichern können, um lange Renderingzeiten zu vermeiden. | tbd |  |  |  |
| US_303 | Eine Applikation | Als Nutzer will ich nur eine App bedienen müssen, um die Daten zu übersetzen und anzuzeigen. | tbd |  |  |  |
| US_304 | Übersetzung der CAD Dateien | Als Nutzer will ich die CAD Dateien übersetzen, um die Antennen darstellen zu können. | tbd |  |  |  |
| US_401 | Deaktivierbarkeit der Feldstärke | Als Nutzer will ich die Darstellung der Feldstärken an- und ausschalten, um auch die Antenne alleine betrachten zu können. | tbd |  |  |  |
| US_403 | Kombinierte Darstellung von Antenne und Feldstärke | Als Nutzer will ich, dass die Antenne und die Feldstärke kombiniert (kombinierte 3D Modelle) dargestellt werden. | tbd |  |  |  |
| US_404 | Skalierung der Feldstärke | Als Nutzer will ich, dass die Darstellung der Feldstärke zu jedem Zeitpunkt die gesamte zur Verfügung stehende Fläche des Bildschirms ausfüllt, um jederzeit einen ganzheitlichen Überblick über die Feldstärke zu haben. | tbd |  |  |  |
| US_405 | Logarithmische und Lineare Darstellung | Als Nutzer will ich, zwischen einer linearen und logarithmischen Darstellung der Feldstärke wechseln, um die Ausbreitung der Feldstärke in verschiedenen Situationen effektiv darstellen zu können. | tbd |  |  |  |
| US_406 | Perfomance Indikatoren (Simulationsingenieur) | Als Simulationsingenieur will ich die KPIs: Gauge Länge, Winkel, Peak und den Gain sehen, um die Effektivität der Antenne und deren Feldstärke beurteilen zu können. | tbd |  |  |  |
| US_407 | Perfomance Indikatoren (Kunde) | Als Kunde will ich die KPIs: Gauge Länge, Winkel, Peak und den Gain vereinfacht dargestellt sehen(Ampelfarben) um die Effektivität der Antenne und deren Feldstärke als Laie beurteilen zu können. | tbd |  |  |  |
| US_408 | Toggle der Perfomance Indikatoren (Kunde) | Als Kunde will ich die KPIs an- und ausschalten können, um | tbd |  |  |  |