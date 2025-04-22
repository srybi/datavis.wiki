> Siehe die Spielregeln zu [Standups, Meetings und Besprechungen](https://inf-git.th-rosenheim.de/sep-wif-22/datavis/-/wikis/Spielregeln)

## Besprechung 02.07
- Besprechung Übungsblatt 10:
    - Stand Projektskizze, Poster
    - Durchgang Installationsanleitung, Release Letter
 - Stefan übernimmt final Commit auf PROD
 - Dev Branch wird weiterbestehen
 - Wiki Anpassungen besprochen

## Besprechung 13.06

- Besprechung Usability Test
    -  Ergebnisse siehe [Usability Test](Usability_test)
    -  Erstellung von UT Anforderungen, siehe Issue Board
    -  Zuweisung von UT Anforderungen, siehe Issue Board
- Absprache Ercisson Meeting zur Zukunftsvision, Dienstag

## Besprechung 11.06
- Absprache Fortschritt
- Zukunft TODOs: 
    - Teal Farbe auf Ericsson Blau ändern
    - Feldstärke rotieren als User Story aufnehmen -> Leo
    - Word Vorlage für Protokoll Usability Test -> Tassilo
    - .ppt und Miro Board für Termin Dienstag -> Tassilo
- Absprache Übungsblatt 7
- Reevaluierung der Sprint #3 Userstory Weights
- Reevaluierung der Sprint #3 Qualitätsanforderung Weights
- Leo übernimmt Erstellung von Slides zu: Sprint Backlog, Velocities und Future Outlook


## Besprechung 06.06
- Dominik: Skalierungsfaktor durch viel ausprobieren herausgefunden (1-0,5 ist gut) Hardgecodeter Skalierungsfaktor wegen merge-conflicts vorläufig drin gelassen obwohl er nicht verwendet wird.
- Antennenmodell Skalierung muss noch behandelt werden: Frage: Wie misst man Modellgröße?
- Leo: Management Page für Antennen/Feldstärken/Metadaten angelegt. 
- Permissions beim Reinladen werden über Android 9 Methode gelöst -> Die Methode is deprecated for Android 11. Leo testet ActivityResultLauncher. Dominik: Intent kann man mit data.extras Strings übergeben
- (?)- Button in Import und Management Page wäre hilfreich
- Tassilo: Folder-Read angelegt. Bottom-Sheet zeigt jetzt einzelne Metadaten.
- Elegantere Lösung statt einzelner Methoden: SQL Request List für alle Metadaten erstellen und als Observable Livedata behandeln
- Ladezeiten schwer darstellbar da kompletter Screen einfriert
- Dominik baut Immediate Progressbar ein
- Error Handling zugewiesen
- Präsentation für 13.06 noch zu bearbeiten

## Besprechung 29.05
- Ergebnisse
     - Tassilo: Metadaten Objekt ausgebaut und an Datenbank angeschlossen, .csv Dateien können ausgelesen werden und nach Dateiname wird Typ zugewiesen. Schwierigkeit bei den Permissions beim auslesen von .csv Dateien -> gelöst
     - Dominik: Importmaske erweitert. Import von Antennen Datein sowie Feldstärken FFS Datein.  Bugfix der ImportMaske. Datenbank: Funktionen für MainThread sowie BackgroundThread erstellt.
     - Samuel: Anweisungen in der App umgesetzt. In der Hauptansicht als (?) Button der zu einem neuen Sheet führt.
     - Leo: Persistierung der .ffs Datei in der Datenbank. Komplizierter/mehr Aufwand als erwartet. Einlesen der .ffs und Wechsel der Frequenzen anhand Slider im Bottom Sheet funktioniert
- Qualitätsanforderungen angepasst - Nichtfunktionale ins Product Backlog -> Samuel legt User Stories an
- Qualitätsanforderungen: Größere Verbesserungsansatzpunkte als Epics aufgenommen
- Präsentation Slides besprochen -> Jeder bearbeitet noch
- Sprint #3 Backlog besprochen und neu abgeschätzt


## Besprechung 04.05

- Neues Label im Dev-Board: **Redo**, als Auffangbecken für Issues die nicht im Spring n abgeschlossen werden konnten und im Sprint n+1 wieder aufgenommen werden.
- Tobias Mann muss die Korrektheit der fachlichen Daten/Attributstype bestätigen
- Tassilo vervollständigt Glossar zusammen mit issue 28

## Besprechung 02.05

Dominik, Leo, Tassilo

- Brainstorming, siehe [Miro-Board](https://miro.com/welcomeonboard/aUlaTGJTQ3hlRlVrQUdiRkM4UnZ5S2FsQU56QVdmTTJ6ZTJnUmRIUU5weFJwUGMwQkZBOXRiUmhuMEtTYVJHdHwzNDU4NzY0NTIxNDI5ODAxODIy?share_link_id=828847785935)
- Festlegen Packagestruktur
- Vorbereitung Teammeeting

## Standup am 30.03

- Vorzeigen Ergebnisse zur Präsentation
- Absprache zur Präsentation
- Kundengespräch vorbereitet