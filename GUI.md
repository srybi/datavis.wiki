_STAND: 23.05.2022 Ü5 GUI_

Zur Erstellung des Designs und zur Visualisierung wird das online-Tool Figma eingesetzt. Die dort erstellten Masken sind [hier](https://www.figma.com/file/QHbqKhyiuLDG0ezcUDcHVu/datavis?node-id=0%3A1) einzusehen. 
Ein interaktives Click-Through finden Sie [hier](https://www.figma.com/proto/QHbqKhyiuLDG0ezcUDcHVu/datavis?node-id=1%3A2&scaling=scale-down&page-id=0%3A1&starting-point-node-id=1%3A2)



![GUI](./resources/datavis_gui.png)

#### Beschreibung

**Startansicht** (1) mit Liste an Antennen  
Jede Antenne kann einzeln durch die jeweilige Checkbox links neben der Modellbezeichnung ([Datenmodell Antenne](https://inf-git.th-rosenheim.de/sep-wif-22/datavis/-/wikis/Datenmodell#antenne)) ausgewählt und durch das x rechts neben der Modellbezeichnung aus der Liste gelöscht werden  

**Drop-down Menü** (2) mit Auswahlmöglichkeiten "Import" und "About"  

**About-Ansicht** (3) mit Infos zur App und Entwicklung  

**Import-Ansicht** (4)  
Auswahl / Hinzufügen einer Antenne ([Datenmodell Antenne](https://inf-git.th-rosenheim.de/sep-wif-22/datavis/-/wikis/Datenmodell#antenne))  
Hinzufügen von Metadaten und Farfield Source Dateien (.ffs) ([Datenmodell Feldstärke](https://inf-git.th-rosenheim.de/sep-wif-22/datavis/-/wikis/Datenmodell#feldstärke))  
Abschließende Speicherung durch "Save" - Button  

Durch drücken des Buttons "Open In AR" werden die ausgewählten Antennen mit ihren Feldstärken in der **Ansicht AR** (5) angezeigt  

**Bottom Sheet** (6)  
Wechsel zwischen den Antennen durch drücken der Pfeile links und rechts neben der Modellbezeichnung der Antenne  
Scrollbare Info-Box mit Daten zur Feldstärke  
Anzeige der aktuellen Frequenz und des aktuellen Tilts  
Beide sind durch Drücken der jeweils rechten und linken Pfeile veränderbar  
Toggle für Wechsel zwischen linearer und logarithmischer Skalierung der Feldstärke  
Übernehmen der Veränderungen durch drücken auf Button "Apply Changes"