[[_TOC_]]

### TODO


a) im Projekt-Wiki und 
b) in entsprechenden Tickets (Product Backlog) 
zu dokumentieren. 

Dokumentieren Sie alle Qualitätsanforderungen, welche bisher nicht als Akzeptanzkriterien formuliert werden konnten. Überlegen Sie insbesondere, wie sie diese testen wollen. 

## Angriffsszenarien 

- Keine?
- Datavis besitzt keinerlei Online Verbindungen bzw. Funktionen. 
- Der einzige Input kann über die Importfunktion erfolgen. Darüber kann versucht werden nicht vorgesehene Daten zu Importieren. (Beschränkung von IOmportierbaren DateiTypen, Abbruch der Importverarbeitung wenn Daten nicht dem Erwartetem Shema folgen)

## Dokumentieren Sie, wie/wer  das System betrieben werden soll, Cloud oder OnPremise? 

- Tobias?
- Als APK updatebar
- Das Projekt Datavis soll von Erricsons IT-Abteilung betrieben werden. 
- Bei Datavis handelt es sich um eine Android Applikation ohne Online Funktionalität. Der einzige Input für dieses Sytem sind Antennen/Feldstärken Daten, welche über einen FilePicker geladen werden. Es handelt sich somit um eine "OnDevice" Applikation. 

## Werden Monitoring-Werkzeuge verwendet? 
 - Nicht notwendig
 - Bei Datavis handelt es sich um eine Android Applikation die nur auf dem installierten Gerät läuft. 
 - evtl. [ACRA](https://github.com/ACRA/acra) - Android Crash Reporting nutzen ?

##  Überlegen und dokumentieren Sie Ihr Konzept zur Darstellung und Behandlung von Fehlern. 
- ignorieren
- Meldung dass eingelesene Datei falsch ist
- Statt crash Abbruch des Renderings -> Return zu Main Acitivity mit Meldung?
 - evtl. [ACRA](https://github.com/ACRA/acra) - Android Crash Reporting nutzen ?

## Internationalisierung und 
- Englisch erstmal. Vllt Deutsch als bonus. Wir haben nicht viel text -> Deutsch unnötig?
- i18n: Sprach Datei für Enlisch existiert schon und wird genutzt. -> Dadurch können mit geringem Aufwand neue Sprachen hinzugefügt werden. 


## Lokalisierung, 
- egal
- l10n: N/A 

## Berechtigungen und Authentisierung, o.ä.
- Keine separation notwendig
- Datavis bbietet und benötigt kein Rechte System 
- Auf dem Installierten Gerät werden Zugriffsrechte benötigt: Zugriff uaf das FileSystem, Zugriff auf die Kamera