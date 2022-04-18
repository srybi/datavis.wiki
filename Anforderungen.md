# Anforderungen

## Epics

> IDs der Epics: Prefix 'E\_' Aufsteigend Nummeriert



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

<table>
<tr>
<th>ID</th>
<th>Name</th>
<th>Beschreibung</th>
<th>Komplexität</th>
<th>Priorität</th>
<th>Quelle</th>
<th>Akzeptanzkriterien</th>
</tr>
<tr>
<td>US_101</td>
<td>Freie Positionierung der Antenne im Raum</td>
<td>Als Nutzer will ich das Modell der Antenne frei im Raum platzieren können, um verschiedene Sichtweisen auf die Antenne zu haben.</td>
<td>S</td>
<td>

</td>
<td>Kunde(Tobias Mann)</td>
<td>- Nutzer kann die ebene Fläche auf der das Objekt platziert wird vorher frei wählen.</td>
</tr>
<tr>
<td>US_102</td>
<td>Änderung der Position der Antenne im Raum</td>
<td>Als Nutzer will ich die Position der Antenne im Raum ändern können, um verschiedene Sichtweisen direkt zu vergleichen.</td>
<td>tbd</td>
<td>

</td>
<td>

</td>
<td>- Nutzer kann die Position der Antenne ändern.</td>
</tr>
<tr>
<td>US_103</td>
<td>Anweisungen in der App</td>
<td>Als Nutzer will ich Anweisung/Hinweis erhalten, um zu wissen wie die Applikation bedient werden muss.</td>
<td>tbd</td>
<td>

</td>
<td>

</td>
<td>

\- Es gibt eine Hilfe Funktion, die den Nutzer bei der Bedienung der App unterstützt. <br>- Zum jedem wesentlichen Interaktionselement existiert ein Tooltip <br>-
</td>
</tr>
<tr>
<td>US_104</td>
<td>Basisdaten von Antenne und Feldstärke</td>
<td>Als Nutzer will ich Daten über die Objekte angezeigt bekommen, um bei Bedarf schnell Informationen zu den angezeigten Objekten zu erhalten.</td>
<td>tbd</td>
<td>

</td>
<td>

</td>
<td>

\- Es ist ein Info Icon vorhanden. <br>- Beim Klick auf das Info Icon werden dem Nutzer Daten über die aktuell angezeigte Antenne sowie Feldstärke angezeigt <br>- Duale Darstellung von Feldstärke und Metadaten <br>- Es werden Daten wie: Modell der Antenne, Sendeleistung, Frequenz, etc. angezeigt.
</td>
</tr>
<tr>
<td>US_105</td>
<td>Farbliche Darstellung der Feldstärke</td>
<td>Als Nutzer will ich die Signalstärke farblich dargestellt bekommen, um die Feldstärke besser zu verstehen.</td>
<td>tbd</td>
<td>

</td>
<td>

</td>
<td>

\- Die Darstellung der Feldstärke ist farblich <br>- Die Farbe ändert sich mit der Abnahme der Feldstärke <br>- (Optional) Der Nutzer kann auf einen Modus für starken Kontrast umschalten
</td>
</tr>
<tr>
<td>US_106</td>
<td>Form der Visualisierung der Feldstärken</td>
<td>Als Nutzer will ich die Signalstärke im Raum als (Koordinaten-)Punkt und als Schleier angezeigt bekommen, um ein tieferes Verständnis der Feldstärke zu erreichen.</td>
<td>tbd</td>
<td>

</td>
<td>

</td>
<td>
- Der Nutzer kann wechseln zwischen der Darstellung als Schleier oder Punkt <br />
- (Optional) Der Nutzer kann sowohl Schleier- aus auch Punktdarstellung gleichzeitig anzeigen 
<br>
- Die Punkte werden als Vektorpfeile dargestellt
</td>
</tr>
<tr>
<td>US_201</td>
<td>Hochladen von Rohdaten</td>
<td>Als Simulationsingenieur will ich Rohdaten in die App hochladen, um diese visuell darzustellen.</td>
<td>tbd</td>
<td>

</td>
<td>

</td>
<td>

\- Der Nutzer kann Dateien die auf dem Speicher des Smartphones liegen auswählen <br>- Es werden nur bestimmte Dateiformate zugelassen (.stp, .ffs) <br>- Der Nutzer kann mehrere Dateien auf einmal auswählen <br>- Die App speichert den Pfad zu diesen Dateien um sie übersetzen zu können
</td>
</tr>
<tr>
<td>US_202</td>
<td>Nutzung ohne Rohdaten</td>
<td>Als Kunde will ich keine Rohdaten in die App hochladen müssen, um die App zu benutzen.</td>
<td>tbd</td>
<td>

</td>
<td>

</td>
<td>

\- Die App bietet eine vordefinierte Auswahl an Antennen und ihren zugeordneten Feldstärken <br>- Der Nutzer kann seine Auswahl treffen und die Antenne zusammen mit ihrer Feldstärke betrachten
</td>
</tr>
<tr>
<td>US_203</td>
<td>Mehrere Feldstärken pro Antenne</td>
<td>Als Nutzer will ich zu einer Antenne mehrere zugehörige Feldstärken anzeigen können, um verschiedenen Feldstärken einer Antenne visuell zu vergleichen.</td>
<td>tbd</td>
<td>

</td>
<td>

</td>
<td>
- Einer Antenne können mehrere .ffs-Datein zugeordnet werden <br>
- Durch eine Interaktion kann zwischen den verschiedenen Feldstärken gewechselt werden (Slider)
</td>
</tr>
<tr>
<td>US_204</td>
<td>Einstellung von Paramtern</td>
<td>Als Nutzer will ich die Paramter, der angezeigten Feldstärke, anpassen, um die Änderung der Feldstärke bei verschiedenen Parametern zu vergleichen.</td>
<td>tbd</td>
<td>

</td>
<td>

</td>
<td>

\- Die Paramater erscheinen ersten wenn bereits eine Antenne mit ihrer Feldstärke dargestellt ist <br>- In der App sind eine begrenzte Auswahl an Paramater zur Verfügung, die durch eine Interaktion angepasst werden können <br>- Die Feldstärke der ausgewählten Antenne verändert sich anhand der Interaktion mit den Parametern
</td>
</tr>
<tr>
<td>US_205</td>
<td>Gleichzeitige Darstellung mehrerer Antennen und Felstärken</td>
<td>Als Nutzer will ich mehrere Antennen und ihre zugehörigen Feldstärken gleichzeitig anzeigen, um sie vergleichen zu können.</td>
<td>tbd</td>
<td>

</td>
<td>

</td>
<td>

\- Wenn eine Antenne bereits platziert wurde, wird dem Nutzer die Möglichkeit geboten eine weitere zu platzieren <br>- Es darf die gleiche Antenne mehrmals platziert werden <br>- Die Feldstärke und die Antenne dürfen sich überschneiden
</td>
</tr>
<tr>
<td>US_301</td>
<td>Möglichst geringe Abweichung zwischen den Darstellungen</td>
<td>Als Simulationsingenieur will eine annähernde Übereinstimmung der AR-Darstellung, sowie der CST-Darstellung, um Unstimmigkeiten zu vermeiden.</td>
<td>tbd</td>
<td>

</td>
<td>

</td>
<td>- Zwischen der CST-Darstellung und der Darstellung in der App ist keine starke Abweichung zu erkennen</td>
</tr>
<tr>
<td>US_302</td>
<td>Speicherung des 3D-Modells</td>
<td>Als Nutzer will ich das generierte 3D Modell abspeichern können, um lange Renderingzeiten zu vermeiden.</td>
<td>tbd</td>
<td>

</td>
<td>

</td>
<td>- Möglichkeit ein 3D Modell abzuspeichern - Möglichkeit ein gespeichertes 3D Modell aus dem lokalen Speicher darzustellen.</td>
</tr>
<tr>
<td>US_303</td>
<td>Eine Applikation</td>
<td>Als Nutzer will ich nur eine App bedienen müssen, um die Daten zu übersetzen und anzuzeigen.</td>
<td>tbd</td>
<td>

</td>
<td>

</td>
<td>- Interpretation und Darstellung der .ffs/.step Daten muss in der App passieren. <br> - Die App muss aus CST exportierten .ffs Datein umgehen können. (Ein 3D Modell erstellen können) <br>- Die App muss mit aus Creo exportierten .step Datein umgehen können. (Ein 3D Modell erstellen können)</td>
</tr>
<tr>
<td>US_304</td>
<td>Übersetzung der CAD Dateien</td>
<td>Als Nutzer will ich, dass die CAD Dateien übersetzt werden, um die Antennen darstellen zu können.</td>
<td>tbd</td>
<td>

</td>
<td>

</td>
<td>- CAD/.step Datein müssen aus dem lokalen Speicher auswählbar sein. - Die App muss .step Datein direkt in eine Darstellbare Form (.glb) konvertieren können.</td>
</tr>
<tr>
<td>US_305</td>
<td>Übersetzung der .ffs Dateien</td>
<td>Als Nutzer will ich, dass die .ffs Dateien übersetzt werden, um die Feldstärken darstellen zu können.</td>
<td>tbd</td>
<td>

</td>
<td>

</td>
<td>- .ffs Datein müssen aus dem lokalen Speicher auswählbar sein. <br>- Die App muss die .ffs Datein direkt in eine Darstellbare Form konvertieren können.</td>
</tr>
<tr>
<td>US_401</td>
<td>Deaktivierbarkeit der Feldstärke</td>
<td>Als Nutzer will ich die Darstellung der Feldstärken an- und ausschalten, um auch die Antenne alleine betrachten zu können.</td>
<td>tbd</td>
<td>

</td>
<td>

</td>
<td>- Feldstärken über Toggle ein- und ausblendbar</td>
</tr>
<tr>
<td>US_403</td>
<td>Kombinierte Darstellung von Antenne und Feldstärke</td>
<td>Als Nutzer will ich, dass die Antenne und die Feldstärke kombiniert (kombinierte 3D Modelle) dargestellt werden.</td>
<td>tbd</td>
<td>

</td>
<td>

</td>
<td>- Leicht transparente Darstellung des Feldes, sodass die Antenne sichtbar bleibt <br> - Die Antenne dient als Ankerpunkt für die Feldstärke</td>
</tr>
<tr>
<td>US_404</td>
<td>Skalierung der Feldstärke</td>
<td>Als Nutzer will ich, dass die Darstellung der Feldstärke angemessen groß (im Vergleich zur Realgröße) ist, um jederzeit einen ganzheitlichen Überblick über die Feldstärke zu haben.</td>
<td>tbd</td>
<td>

</td>
<td>

</td>
<td>- (Optional) Beim initialen Laden deckt die angezeigt Feldstärke den gesamten Bildschrim ab <br> - Entfernt/Nähert sich der Nutzter von der dargestellten Antenne, wird die dargestellte Feldstärke kleiner/größer. </td>
</tr>
<tr>
<td>US_405</td>
<td>Logarithmische und Lineare Darstellung</td>
<td>Als Nutzer will ich zwischen einer linearen und logarithmischen Darstellung der Feldstärke wechseln, um die Ausbreitung der Feldstärke in verschiedenen Situationen effektiv darstellen zu können.</td>
<td>tbd</td>
<td>

</td>
<td>

</td>
<td>Unmittelbarer, über Toggle gesteuerter Wechsel zwischen linearer und logarithmischer Darstellung</td>
</tr>
<tr>
<td>US_406</td>
<td>Perfomance Indikatoren</td>
<td>Als Simulationsingenieur will ich die KPIs: Gauge Länge, Winkel, Peak und den Gain sehen, um die Effektivität der Antenne und deren Feldstärke beurteilen zu können.</td>
<td>tbd</td>
<td>

</td>
<td>

</td>
<td>
- Die App kann KPIs der gerade angezeigten Feldstärke anzeigen <br>
- Die KPIs ändern sich abhänging von der dargestellten Feldstärke (Änderung der Frequenz)
<br>
- Die KPIs werden je nach Qualität eingefärbt
<br>
- Die KPIs können ein- und ausgeblendet werden 
</td>
</table>

