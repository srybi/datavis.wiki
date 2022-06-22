Weitere technische Beschreibungen und Formeln im Zusammenhang mit .ffs Dateien sind auf der Website von CST Studio zu finden: [Farfield Calculation Overview](https://space.mit.edu/RADIO/CST_online/mergedProjects/3D/special_postpr/special_postpr_pp_farfield.htm#Transverse_Components_with_Different_Polarizations)

<table>
<tr>
<th>Item</th>
<th>Beschreibung</th>
<th>Weblink</th>
</tr>

<tr>
<td>

```math
\theta \; \vartheta
```

Theta

</td>
<td>

Zenit-Winkel der Sphärenkoordinaten
</td>
<td>
</td>
</tr>

<td>

```math
\phi \; \varphi
```

Phi

</td>
<td>

Azimut-Winkel der Sphärenkoordinaten
</td>
<td>
</td>
</tr>

<tr>
<td>Beam</td>
<td>Deutsch: (Sende)-Keule. Lokale, oder globale Maxima der Strahlung, die die Richtcharakteristik darstellen. <br>
Antennendiagramme werden oft logarithmisch in Dezibel aufgetragen, da die Nebenkeulen um mehrere Größenordnungen kleiner sein können als die Hauptkeule und bei linearer Auftragung nicht zu erkennen wären. </td>
<td>

[Weiterführender Artikel](https://verkotan.com/2021/beamforming-antennas-how-they-work-and-are-tested/)
</td>
</tr>

<tr>
<td>Bottom Sheet</td>
<td>Grafische Benutzeroberfläche, die ergänzende Inhalte darstellt und an der unteren Seite der mobilen Applikation fixiert ist.</td>
<td>

[Dokumentation](https://material.io/components/sheets-bottom#usage)
</td>
</tr>

<tr>
<td>CREO</td>
<td>Simulationssoftware von physischen Prototypen</td>
<td>

[CREO-Link](https://www.ptc.com/de/products/creo/simulation)
</td>
</tr>
<tr>
<td>CST</td>
<td>CST Studio Suite - Zur Entwicklung, Analyse und Optimierung elektromagnetischer (EM) Komponenten und Systeme. <br> Hier genutzt vor allem zur numerischen Simulation u.a. von RF (radio frequency) Problemen</td>
<td>

[CST-Link](https://www.3ds.com/de/produkte-und-services/simulia/produkte/cst-studio-suite/)
</td>
</tr>
<tr>

<td>Directivity</td>
<td>

Deutsch: Richtcharakteristik  ![Formula](https://wikimedia.org/api/rest_v1/media/math/render/svg/0ad4d7f2f75336eb8460fda52de85f499d2a1bb1)
Das Verhältnis zwischen der Strahlungsintensität in einer bestimmten Richtung der Antenne und der über alle Richtungen gemittelten Strahlungsintensität. <br>(Parameter ‚Directivity‘ nicht für: "Wohin strahlt die Antenne?" sondern für: "Wie stark bevorzugt die Antenne ihre Vorzugsrichtung?" oder "Wie stark bündelt die Antenne ihre Sendeleistung?")
<td>

[Wikipedia](https://en.wikipedia.org/wiki/Directivity)
</td>

</tr>

<td>Downtilt (Tilt)</td>
<td>

A<span dir="">bwärtsneigung der Strahlrichtung einer Mobilfunkantenne</span>.

Mechanisch, aber auch elektrisch durch <span dir="">Änderung der elektrischen Eigenschaften</span> möglich. Der Tilt in Grad beeinflusst die Ausprägung der Feldstärke.


Für uns: Eine .ffs Datei und Feldstärke wird einem Tilt zugeordnet. Dieser Tilt wird aus dem Dateinamen ausgelesen. 
</td>
<td>

[Weiterführend](https://www.kpperformance.com/Antenna-Downtilt-A-Practical-Overview.html)

</td>
</tr>

<tr>
<td>Feldstärke</td>
<td>
Für uns *Umgangssprachlich* synonym: Antenna Pattern, Fernfeld <br>
Die grafische Darstellung der räumlichen Verteilung der abgestrahlten Energie

</td>
<td>

[Wikipedia - Far Field](https://en.wikipedia.org/wiki/Near_and_far_field#Classical_EM_modelling)

</td>
</tr>

<tr>
<td>Fernfeld</td>
<td>

Im Gegensatz zum _Nahfeld_, welches die unmittelbare Nähe der Antenne beschreibt und keine Abstrahlung aufweist, ist das _Fernfeld_ das elektromagnetische Feld der Antenne.
</td>
<td>
</td>
</tr>

<tr>
<td>Fling-Up</td>
<td>
Eine Fingerbewegung des Nutzers mit folgenden Ablauf. Finger am Bildschirm -> Scroll nach Oben -> Während der Scroll Bewegung wird der Finger abgehoben
</td>
<td>

[Beschreibung](https://www.informit.com/articles/article.aspx?p=2262133&seqNum=3#:~:text=For%20example%2C%20a%20fling%20gesture,stop%20before%20lifting%20the%20finger).)
</td>
</tr>

<tr>
<td>Frequenz</td>
<td>
Die Frequenz der elektromagnetischer Wellen, gemessen in MHz. 

Die Feldstärke/das Antennendiagramm stellt die Winkelabhängigkeit der Abstrahlung für eine bestimmte Frequenz dar, d.h. für uns: Die .Feldstärke ist abhängig von der Frequenz.


In einer .ffs Datei stehen die Anzahl der Frequenzen und die Frequenzen im Header.

</td>
<td>

</td>
</tr>


<tr>
<td>Front-to-Back Ratio</td>
<td>
Siehe unten Tool Output - Total_power_30deg
</td>
<td>

</td>
</tr>

<tr>
<td>.ffs</td>
<td>Dateiformat Far Field Source</td>
<td>

[Formatbeschreibug](https://space.mit.edu/RADIO/CST_online/mergedProjects/3D/special_overview/special_overview_farfieldsource_file.htm)
</td>
</tr>
<tr>
<td>Gain</td>
<td>

Deutsch: Antennengewinn G - `G = D * n` mit Directivity(Richtfaktor) D und Wirkungsgrad n der Antenne.

Angegeben in Dezibel dB
<td>

[Wikipedia](https://en.wikipedia.org/wiki/Gain_(antenna))
</td>
</tr>

<tr>
<td>.glb</td>
<td>
Binäres glTF für schnellere Ladezeiten
</td>
<td>

</td>
</tr>
<tr>
<td>.gltf</td>
<td>
"Graphics Language Transmission Format" <br/> Lizenzfreie Spezifikation für die effiziente Übertragung und das Laden von 3D-Szenen und -Modellen durch Engines und Anwendungen
</td>
<td>

[glTF-Link](https://www.khronos.org/gltf/)

</td>
</tr>

<tr>
<td>HPBW</td>
<td>Half Power Beam Width (HPBW) ist eine Winkelbreite (in Grad), die auf der Hauptkeule eines Antennendiagramms an den Punkten gemessen wird, an denen die Signalleistung halb so groß ist wie ihr Spitzenwert.
<td>

[Beschreibung](https://www.everythingrf.com/community/what-is-half-power-beam-width)
</td>
</tr>

<tr>
<td>Hauptkeule</td>
<td>Ausgeprägtester "Beam" der Antenne, beabsichtige Vorzugsrichtung.
<td>

[Veranschaulichung](https://www.wikiwand.com/de/Antennengewinn#Anwendung_und_Vorteile)

</td>
</tr>

<tr>
<td>Intensity</td>
<td>

Deutsch: Strahlungsintensität oder: Intensität
Die Intensity in einer bestimmten Richtung ist definiert als die von einer Antenne pro Raumwinkeleinheit abgestrahlte Leistung. <br> **Achtung!** Intensität ist für uns *nur* eine Komponente eines Vektors, dessen Vektorschar die Feldstärke ausmacht. (Siehe [Formeln](https://inf-git.th-rosenheim.de/sep-wif-22/datavis/-/wikis/Sample-Calculation) )<br>

Kann auch angegeben werden in Leistung pro Raumwinkel [W/sr] oder die E-Feldstärke [V/m] oder die magnetische Flußdichte [T]

<td>

[Weiterführend](https://www.biancahoegel.de/wissen/strahlung/strahlungsintensitaet.html)

</td>
</tr>

<tr>
<td>Isotrop Strahler</td>
<td>

Auch: Isotrope Antenne
Fiktive, idealisierte Referenz-Antenne die in alle Richtungen verlustlos gleich abstrahlt, als Bezugsgröße / Referenzgröße für Gain-Angaben in dB_i
<td>

[Weiterführend](https://www.radartutorial.eu/06.antennas/Isotroper%20Kugelstrahler.de.html)

</td>
</tr>

<tr>
<td>Keule</td>
<td>

Englisch: Lobe - Ausgeprägte Strahlung in einem Antennendiagramm

Unterscheidung zwischen Hauptkeule, Nebenkeulen und anderen.
</td>
<td>

[Wikipedia](https://en.wikipedia.org/wiki/Radiation_pattern)
</td>
</tr>

<tr>
<td>Multi-Beam Antenna</td>
<td>Antenne mit mehreren (oftmals steuerbaren, üblicherweise gleichberechtigten) Vorzugsrichtungen</td>
<td>

[Veranschaulichung](https://www.semanticscholar.org/paper/An-Effective-Design-Procedure-of-Multibeam-Phased-Chou/34ed8407a0c15bbcfe40c1c77160aab146f1fc60)

</td>
</tr>

<tr>
<td>.obj</td>
<td>Verbreitetes Datenformat zur Speicherung von 3D Geometrie. Lesbar in sceneform, AR Core, Unity</td>
<td>

[Wikipedia](https://de.wikipedia.org/wiki/Wavefront_OBJ)
</td>
</tr>

<tr>
<td>RAS-Metadaten</td>
<td>In .ffs Datei mitgegebene Informationen zur Feldstärke: (in Watt)<br> <em>Radiated</em> - Abgestrahlte Leistung;<br><em>Accepted</em> - Angenommene Leistung; <br> <em>Stimulated</em> - Eingespeiste Leistung </td>
<td>

</td>
</tr>

<tr>
<td>.step</td>
<td>auch: .stp - Dateiformat technischer CAD Dateien</td>
<td>

[ISO 10303-21](https://en.wikipedia.org/wiki/ISO_10303-21)
</td>
</tr>

<tr>
<td>Yagi</td>
<td>

<span dir="">Eine </span>**Yagi-Uda-Antenne**<span dir=""> (häufige Bezeichnung auch </span>**Yagi-Antenne**<span dir="">) ist eine Richtantenne für den terrestrischen Fernsehempfang.</span>
</td>
<td>

[Wikipedia](https://de.wikipedia.org/wiki/Yagi-Uda-Antenne)
</td>
</tr>
<tr>
<td>URI (Android)</td>
<td>

<span dir="">Eine </span>**URI**<span dir=""> identifiziert eine Ressource auf dem Android Phone. Ähnlich wie eine URI im Web.</span>
</td>
<td>

[Wikipedia](https://de.wikipedia.org/wiki/Uniform_Resource_Identifier) <br>
[Android Developer](https://developer.android.com/reference/java/net/URI)
</td>
</tr>


</table>


### Tool-Output - Synth_Array_Data

Tool-Output der 3D-Antennen-Daten mit automatisch generierten Metadaten. <br>
Der Name des Outputs wird manuell generiert und erscheint in dem Ordnernamen und den Namen der .ffs Dateien



**Struktur**: <br>
1 Ordner -  ([Antennen-Typnummer]_Data) - *Synth_Array_Data* 

n Feldstärken (.ffs) Dateien -  ([Antennen-Typnummer]_T[Tiltwinkel]) - *"Synth_Array_T02"*

Jede .ffs Datei enthält m Frequenzen 

35 Metadaten-Dateien (.csv) 



**Metadaten**:

Eine Matrix: 1. Spalte gibt Frequenzen, 1. Zeile gibt den Tilt, der Rest gibt die jeweiligen Messwerte 

Besonderheit: Unendlich (Inf) ((CPR0dB)) und negative Zahlen möglich 


#### Daten
(Kommentare Tobias Mann in Klammern)

<table>
<tr>
<th>Item</th>
<th>Beschreibung</th>
<th>Relevanz</th>
</tr>

<tr>
<td>
Synth_Array_T[nn]
</td>
<td>
Feldstärken <br> [nn] - Beabsichtigter Tilt „Wieviel ° unter dem Horizont ist das Intensitätsmaximum?“
</td>
<td>
Hauptbestandteil
</td>
</tr>



<tr>
<td>
CPR_Compliance_10dB<br>CPR_Compliance_15dB<br>CPR_L3dB<br>CPR_L10dB<br>CPR_R3dB<br>CPR_R10dB<br>CPR60m<br>CPR60p
</td>
<td> <b>Unklar</b><br>
Auswertungen für bestimmte Raumwinkel <br> ("Wie stark die +45° polarisierte Antenne -45° polarisierte Anteile ausstrahlt und umgekehrt") <br>

 CPR: [Cross-Polar Ratio; Cross-Polar Discrimination? ](https://www.ngmn.org/wp-content/uploads/BASTA-Passive-Antennas-WP12.0.pdf)

</td>
<td>
Unwichtig
</td>
</tr>


<tr>
<td>
Directivity_dBi<br>
</td>
<td>
Siehe Directivity oben
</td>
<td>
Wichtig
</td>
</tr>

<tr>
<td>
HHPBW_deg<br>
H10dBBW_deg
</td>
<td>
<b>Visualisierbar</b><br>
Horizontale Breite der Hauptkeule; definiert über die Halbe Leistung gegenüber dem Maximum -3dB <br>
H10dBBW_deg - 10% der Leistung gegenüber dem Maximum -10dB
</td>
<td>
HHPBW: Sehr wichtig

H10dBBW_deg: Unwichtig
</td>
</tr>
<tr>
<td>
VHPBW_deg
</td>
<td>
Wie HHPBW_deg, aber Vertikal
</td>
<td>
Wichtig
</td>
</tr>

<tr>
<td>
Nullfill_dB
</td>
<td>

Wie sehr werden die "tauben" Stellen der Antenne ausgefüllt.

Theorethisch gibt es bei Antennen zwischen den Keulen Minima-Winkel an denen die Abstrahlung auf Null zu geht. Aus Gründen sind diese Winkel aber unterschiedlich stark "ausgefüllt". 

</td>
<td>
Unwichtig
</td>
</tr>

<tr>
<td>
Phi_max<br>Theta_max
</td>
<td>

Richtung in die die Hauptkeule zeigt
</td>
<td>
Hilfreich
(Exaktes anzeigen?)
</td>
</tr>

<tr>
<td>
SLS_20hor_dB<br>SLS_20main_dB<br>SLS_30hor_dB<br>SLS_30main_dB<br>SLS_first_dB<br>SLS_MaxAll_dB<br>SLS_Sec_151_210overHor<br>SLS_Sec_211_260overHor<br>SLS_Sec_261_280overHor<br>SLS_Sec_281overHor_Main<br>SLS_Sec_Main_30overHor
</td>
<td>
Side Lobe Surpression

Messwerte für verschiedene Raumwinkel: „Wie stark ist die stärkste Nebenkeule in diesem Bereich, bezogen auf die Hauptkeule?“
</td>
<td>
Unwichtig
</td>
</tr>

<tr>
<td>
SPR
</td>
<td>
???
</td>
<td>
?
</td>
</tr>

<tr>
<td>
Squint_deg.csv
</td>
<td>
<b>Visualisierbar</b><br>
<i>Die Abweichung von der Strahlrichtung (delta Theta), der so genannte "beam squint" ist Funktion der Frequenz und des Winkels Theta</i><br>

„Wie stark schielt die Antenne?“ … wenn der Downtilt nicht perfekt vertikal arbeitet  – muß nicht, kann aber vielleicht hübsch dargestellt werden.
</td>
<td>
Optional
</td>
</tr>

<tr>
<td>
Tilt_deg<br>TiltDeviation_deg
</td>
<td>
Tilt_deg: Wahrer Tilt<br>
TiltDeviation_deg: Tilt_deg - Tilt[nn]
</td>
<td>
Optional - Wichtig
</td>
</tr>


<tr>
<td>
Total_power_30deg
</td>
<td>

Die Gesamtleistung ist die Wurzel aus der Summe der quadrierten linearen Werte der co-polarisierten und cross-polarisierten Strahlung von einem Antennenport (siehe Formeln).

Die "Front to Back"-Gesamtleistung ± 30° ist definiert als das Verhältnis der Leistung zwischen dem Spitzenwert des Hauptstrahls und dem höchsten Gesamtleistungspegel im 60°-Winkelbereich des azimutalen Schnitts zwischen zwei Grenzen, die jeweils 30° von der Achse entfernt sind

</td>
<td>
Optional
</td>
</tr>

<tr>
<td>
VBTR
</td>
<td>
<b>Unklar</b><br>

Vertikale F/B Ratio?
 (haben damit zu tun, wieviel die Antenne nach rückwärts strahlt. Genau rückwärts bzw. in bestimmten Raumwinkeln. Das ist für uns interessant, ich muß aber nochmal nachfragen, wie die Werte genau zu interpretieren sind.)
</td>
<td>
Optional
</td>
</tr>

<tr>
<td>
Vcut_HorizontDelta_dB
</td>
<td>
???
</td>
<td>
?
</td>
</tr>

</table>