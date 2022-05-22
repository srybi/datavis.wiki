## Zeitraum
09.05.2022 - 23.05.2022

## Plan
- Aufbau des Applikationsgerüsts: Eine funktionierende Applikation mit Interface.
- Dateien können ausgewählt und in die Applikation geladen werden.
- Die Antenne kann dargestellt werden.
- Es können Sphären dargestellt werden, die in späteren Sprints mit der Logik der .ffs Datei verknüpft werden

| ID | Name | Priority | Story Points |
|----|------|------|------|
| [US_101](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/9) | Positionierung der Antenne im Raum | Middle | 3 |
| [US_108](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/21) | Kombinierte Darstellung von Antenne und Feldstärke | Middle | 2 |
| [US_110](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/34) | Feldstärke als Schar von Sphären anzeigen | High | 5 |
| [US_113](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/37) | Farbliche Darstellung von Sphären | Low | 2 |
| [US_201](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/12) | Hochladen von Rohdaten | High | 2 |
| [US_305](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/19) | Interpretation der .ffs Dateien in linearer Darstellung | High | 13 |
| [US_404](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/22) | Skalierung der Feldstärke | Middle | 8 |

**Velocity (Summe der SP):** 35

## Ist
- US_305: .ffs mit mehreren Frequenzen kann gelesen werden und die erste Frequenz wird, Die Anzahl der Frequenzen und die Anzahl der Samples werden auch schon gelesen. Anzahl der Samples werden jedoch nur einmal berechnet.  --> REDO

- US_113: haste selber gemacht

- (Unit Test geschrieben, die händisch gerechnete Werte mit den automatisch berechneten werten vergleichen)


## Erkenntnisse

- US_305: Unterschieldihce .ffs Header, und wir vergleichen ob sie ungefähr gleich sind
- Es sind zuviele Datenpunkte. Beim Betätigen des Sliders muss der gesamte Vorgang noch einmal durch gegeangen sind. Andere Alternative: Die gesamte Interpretation der Datei geschieht schon beim Import. 
- Wechselt die Anzahl der Samples je nach frequenz?
- Für das Farb Mapping der Intensitäten
- Verschiende Android Versionen: Je nach android version wird ein anderes result handling verwendet (eigenes Issue)
  
- deg -> rad
- bei sin(180°) nicht genau 0 