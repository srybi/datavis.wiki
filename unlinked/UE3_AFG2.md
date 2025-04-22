# Anmerkungen für die Überarbeitung von UserStories

## US_101

**Ausnahme:** <br>
Platzierung der Antenne auf einer vertikalen Ebene (z.B. Wand). Ich schätze, dass das hier ausgelagert werden muss in eine neue User Story

| ID | Name | Beschreibung | Komplexität | Priorität | Quelle | Akzeptanzkriterien |
|----|------|--------------|-------------|-----------|--------|--------------------|
| US_102 | Positionierung der Antenne an der Wand | Als Nutzer möchte ich die Antenne an einer verticalen Ebene positionieren können, um ...| M | S | Stefan | - Beim Platzieren der Antenne wird dem Nutzer auch die Möglichkeit gebote eine vertikale Ebene auszuwählen <br> - Der Nutzer kann die vertikale Position der Antenne im Nachhinein ändern |

DK: In neue Userstory auslagern
TH: Neue User Story, sehr geringe Prio und Kompl
LS: +1

## US_105

**Umbennenung der Beschreibung:** <br>
Signalstärke -> Feldstärke

TH: Stimme zu, Feldstärke ist professioneller

DK: Aufteilen nach Sphere, Schleier und Vektoren


Eventuell muss hier der Begriff komplett angepasst werden (siehe [Protokoll 26.04.](./meeting_minutes/Meeting_Minutes_26.04.pdf))


## US_106

**Anmerkung:** <br>
Ich glaube, dass das Aktzenpanzkriterium *(Optional) Der Nutzer kann sowohl Schleier- aus auch Punktdarstellung gleichzeitig anzeigen* die Anforderung selber sprengt. Entweder wir löschen diesen Aktzeptanz punkt oder lagern diesen in eine neue UserStory aus.

DK: In neue Userstory auslagern (Punkte, Schleier und Pfeile)
TH: Same <br>
LS: ggf. müssen wir das anpassen auf die Erkenntnisse aus dem letzten Kundengespräch. Möglichkeit: 3 darstellungsmodi/User stories: Globus mit Farben(Intensität), Verformter Globus mit Farben(Intensität), Verformter Globus mit Farben(Richtung der Polarisation), ?noch etwas?

## US_107

**Ausnahme:** <br>
Die Überschneidung der Antennen bzw. deren Feldstärken muss auf jeden Fall ausgelagert werden. Das sprengt definitiv die US_107

| ID | Name | Beschreibung | Komplexität | Priorität | Quelle | Akzeptanzkriterien |
|----|------|--------------|-------------|-----------|--------|--------------------|
| US_109 | Überschneidung der Darstellungsobjekte | Als Nutzer möchte ich das die Antennen und die Feldstärken sich überschneiden dürfen, um eine Vergleich feststellen zu können. | L | S | Stefan | - Die Platzierung der Antennen darf sich überschneiden <br> - etc... |

> Eventuell sogar in zwei UserStories

DK: In neue Userstory auslagern
TH: Wir können eine Überschneidung mit grafischem Effekt als User Story anlegen. Dann bitte aber mit Low Prio und Hohe Komplexität <br>
LS: Ueberschneidung wie vorgeschlagen auslagern



## US_201

Die einzige Anmerkung, die ich dazu habe ist das letzte Aktzeptanzkriterium. Wenn mehrere .ffs Datein hochgeladen werden, geht es um den Tilt (Wissenstand 29.04.2022). Wie weiß die App welche Struktur diese .ffs Datein verfolgen? Muss der Vorbereiter der App diese Struktur mitdefinieren?

> Eventuelle Auslagerung diese Sonderfalls 

| ID | Name | Beschreibung | Komplexität | Priorität | Quelle | Akzeptanzkriterien |
|----|------|--------------|-------------|-----------|--------|--------------------|
| US_203 | Hochladen mehrere .ffs Datein | Als Vorbereiter möchte ich mehrere .ffs Datein in die App hochladen, um Parameter wie den Tilt darstellen zu können | XL | C | Tobias Mann | - Die App erkennt die Struktur der .ffs Datein <br> **ODER**<br> - Der Nutzer kann die Struktur der .ffs Datein festlegen  |

> Zusammenhand mit US_406

DK:
Die Stuktur der Datei werden wir nicht verändern können. 
Unsere App soll 3D Modelle auf Basis von .ffs Datein anzeigen. 
Um welches Modell/Tilt es sich handelt sollte im Dateinamen stehen. 
Ales andere wird komplexer. 

oder in US_302 wird die Speicherung der Modelle erwähnt. 
Mann kann evtl. beim Speichen extra Datan mitgemen: Tilt, Frequenz etc.  <br>

LS: noch ergänzend: Beim Upload der Daten könnte man dem Nutzer ermöglichen, zu wählen zu welcher Antenne er die Feldstärke zuordnen will und welchen Parameter diese Datei behandelt(Tilt, etc.)

## US_204

Wahrscheinlich müssen wir hier je nach Parameter eine eigene UserStory definieren, also:
* Einstellung der Frequenz
* Einstellung des Tilts
* tbd...

> Zusammenhand mit US_406

DK: Pro Paramater eine Userstory <br>
LS: +1

## Thema 3 & 4

Find ich soweit alles okay.

# US_405
DK: Logaritmische und Lineare Ansicht jeweils in Userstorys aufteilen, <br>
TH: Würde sagen Linear als Basis, dann Log als extra Userstory <br>
LS: Die log bzw lin skalierung sollte auch in dem theme zur interpretation auftauchen, e.g.: Logarithmische Interpretation und Lineare Interpretation . 2 User Stories. In Theme 4 nur eine Story zum wechseln der ansichten

# US_502
DK: Pro Dasis Datei einen UserStory 
LS: Wir sollten mit Herrn Mann ruecksprache halten, welche daten ueber eine antenne anzeigenswert sind.

# US_503

**Auslagerung:** <br>

 | ID | Name | Beschreibung | Komplexität | Priorität | Quelle | Akzeptanzkriterien |
|----|------|--------------|-------------|-----------|--------|--------------------|
| US_504 | Farbliche Darstellung der KPIs | Als Nutzer möchte ich die angezeigten KPIs abhängig von ihrer Qualität farblich gekennzeichnet haben, um diese intuitive beurteilen zu können | M | C | Tobias Mann | Hier könnten dann die Grenzwerte der Farben rein  |

DK: Pro KPI eine Userstory <br>
TH: Evtl als Epic aufnehmen <br>
LS: Die Berechnung(falls noeting) als User Story in die Interpretation der ffs dateien

| ID | Name | Beschreibung | Komplexität | Priorität | Quelle | Akzeptanzkriterien |
|----|------|--------------|-------------|-----------|--------|--------------------|
| US_30X | Berechnung von Parameter X | Als Kunde möchte ich, dass Paramter X aus der .ffs Datei berechnet wird, um ... | S | S | Leo | - Paramter X wird aus den Werten der .ffs Datei berechnet <br> - Paramter X wird für die gegebene .ffs Datei persistiert. - Die Persistierung erfolgt immer nach dem gleichen Schema, sodass die Visualisierung darauf zugreifen kann. |
