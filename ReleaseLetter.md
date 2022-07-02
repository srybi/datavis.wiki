[[_TOC_]]

## Präambel
> **datavis** ist eine Android Applikation, die im Rahmen Moduls "Software Engineering Praxis", der Technischen Hochschule Rosenheim entwickelt wurde. <br>
> Auftraggeber des Projekts ist die Firma Ericsson. Ericsson gehört zu den weltweit führenden Anbietern von Kommunikationstechnologien und -dienstleistungen. <br>
> Ziel der App ist es, die von Ericcson entwickelten Antennen hinsichtlich deren Fernfeld zu visualisieren. Genutzt werden sollte die AR (Augmented Reality) Technologie auf mobilen Endgeräten.

## Auslieferung

Die Auslieferung besteht aus 2 .zip Dateien und  einer .apk Datei

- Erste Zip Datei:
  - Enthält das Code-Repository

- Zweite Zip Datei:
  - Enthält das Wiki-Repository, sowie alle APKs(Zwischenstände der Sprints)
  - Im Wiki Repository ist außerdem die Ausarbeitung der Zukunfsvision enthalten

- APK Datei
  - Finale Release Version der App

## Funktionalität

Der definierte [MVP](Minimum-Viable-Product) konnte erfolgreich umgesetzt werden. Zusätzlich sind folgende Features implementiert:

- Logarithmische Darstellung der Feldstärke
- Angemessene Skalierung der Antenne (Größe der Feldstärke in etwa wie Bildschirm)
- Anpassung der Parameter "Tilt" und "Frequenz" per Bottom Sheet
- Anzeigen der Metadaten
- Import der .ffs und .csv Datei "per Folder-Import"
- Bearbeiten, Löschen von importierten Antennen

## Bekannte Fehler

[Freezes Landscape Mode AR](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/130)

> Nach dem Wechsel in den Landscape mode kommt es bei manchen Geräten zu Freezes. Die Freezes und der selbe Fehler bleibt bestehen beim Wechsel zurück in den Portrait mode <br> > **=> Open Issue in Sceneform**

## Konsequenzen

**Funktionalität wurde getestet und ist garantiert mit folgenden .ffs Dateien und den zugehörigen Metadaten in .csv Format:**

- 20220331_Felddaten_Beispiel.ffs
- 20220424_multifrq.ffs
- 10x1_array_1700MHz_2200MHz_0deg_7deg
- 6x1_array_800MHz_900Mhz_0de_6dega
- 4x3_array_1700MHz_2700MHz_2deg_14deg
- Synth_Array_Data


## Ansprechpartner

Bei Fragen nach Abschluss des Projektes kontaktieren Sie bitte Tassilo Heinemann unter

> TassiloDHeinemann@gmail.com