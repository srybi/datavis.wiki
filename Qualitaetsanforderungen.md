[[_TOC_]]

### TODO


a) im Projekt-Wiki und 
b) in entsprechenden Tickets (Product Backlog) 
zu dokumentieren. 

Dokumentieren Sie alle Qualitätsanforderungen, welche bisher nicht als Akzeptanzkriterien formuliert werden konnten. Überlegen Sie insbesondere, wie sie diese testen wollen.

### Qualitätsanforderungen

- Renderingzeit unter 2 Sekunden halten
- Import im Hintergrund laufen lassen
- Intuitivität kein besonders wichtiger Punkte, da die App von erfahrenen Personen genutzt wird. Deswegen eher: Eingabemöglichkeiten schlicht halten (Datenzuweisung von Metadaten zu Antenne und .ffs)



### Angriffsszenarien 

- Datavis besitzt keinerlei Online Verbindungen bzw. Funktionen. 
- Der einzige Input kann über die Importfunktion erfolgen. Darüber kann versucht werden nicht vorgesehene Daten zu Importieren. (Beschränkung von Importierbaren Dateitypen, Abbruch der Importverarbeitung wenn Daten nicht dem Erwartetem Schema folgen)

### Weiterbetreibung

- Als APK updatebar
- Vollständiges Projekt wird inkl. Quellcode und Dokumentation übergeben -> Auf Verständlichkeit wird Wert gelegt
- Das Projekt Datavis soll von Ericssons IT-Abteilung betrieben werden.
- Bei Datavis handelt es sich um eine Android Applikation ohne Online Funktionalität. Der einzige Input für dieses Sytem sind Antennen/Feldstärken Daten, welche über einen FilePicker geladen werden. Es handelt sich somit um eine "OnDevice" Applikation. 

### Monitoring-Werkzeuge 
 - Nicht notwendig, bei Datavis handelt es sich um eine Android Applikation die nur auf dem installierten Gerät läuft. 
 - evtl. [ACRA](https://github.com/ACRA/acra) - Android Crash Reporting nutzen ?

###  Fehlerbehandlung
- Bei Einlesung falscher Datei: Meldung an den Nutzer
- Statt Crash bei Abbruch des Renderings: Return zu Main Activity mit Meldung
 - evtl. [ACRA](https://github.com/ACRA/acra) - Android Crash Reporting nutzen ?

### Internationalisierung
- i18n: Sprach Datei für Englisch existiert schon und wird genutzt. -> Dadurch können mit geringem Aufwand neue Sprachen hinzugefügt werden. 

### Lokalisierung
- l10n: N/A 

### Berechtigungen, Authentisierung, etc
- Datavis benötigt und bietet keine Funktionstrennung
- Auf dem Installierten Gerät werden Zugriffsrechte abgefragt: Zugriff auf das FileSystem, Zugriff auf die Kamera