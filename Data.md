## Erhaltene Beispielsdaten

Link zu der Datei in der gitlab Wiki:

| Datei      | Beschreibung | Erhalten am     |
| ---        |   ----   |    --- |
| [20220331_Felddaten_Beispiel.ffs](resources/data/20220331_Felddaten_Beispiel.ffs) | Ursprüngliche Beispiel Feldstärken Datei       | 31.03.2022 |
| [20220331_Felddaten_Beispiel.txt](resources/data/20220331_Felddaten_Beispiel.txt)   | Ursprüngliche Beispiel Feldstärken Datei als Text-Export     | 31.03.2022       |
| [datavis_antenna_asm.stp](resources/data/datavis_antenna_asm.stp)  | Beispiel-Antenne von Tobias Mann erstellt       | 31.03.2022      |
| [datavis_antenna_asm.glb](resources/data/datavis_antenna_asm.glb)  | Manuell konvertierte Beispiel-Antenne        | -     |
| [20220424_multifrq](resources/data/20220424_multifrq.ffs)   | Ausführlichere .ffs Datei mit mehreren Frequenzen und Feldstärken        | 24.04.2022      |
| [Synth_Array_Data](resources/data/Synth_Array_Data.zip)   | Ericsson Tool-Export Ordner, von Tobias bereitgestellt        | 19.05.2022      |
| [4x3_array_1700MHz_2700MHz_2deg_14deg](resources/data/4x3_array_1700MHz_2700MHz_2deg_14deg.zip)  | Einzelfrequenz-FFS-Dateien, Metadaten, Screenshot mit Antennen-Kurzinfo    |    31.05.2022 |
| [6x1_array_800MHz_900Mhz_0de_6dega](resources/data/6x1_array_800MHz_900Mhz_0de_6deg.zip) | Einzelfrequenz-FFS-Dateien, Metadaten, Screenshot mit Antennen-Kurzinfo       |    31.05.2022 |
| [10x1_array_1700MHz_2200MHz_0deg_7deg](resources/data/10x1_array_1700MHz_2200MHz_0deg_7deg.zip)  | Einzelfrequenz-FFS-Dateien, Metadaten, Screenshot mit Antennen-Kurzinfo       |    31.05.2022 |
| [datavis_antenna_4x3_asm.step](resources/data/datavis_antenna_4x3_asm.stp)  | primitive-Pseudo-Antenne, in der so ein 4x3-Array stecken könnte…  |    31.05.2022 |
| [datavis_antenna_4x3_asm.glb](resources/data/datavis_antenna_4x3_asm.glb)  | primitive-Pseudo-Antenne, in der so ein 4x3-Array stecken könnte…  |    31.05.2022 |
| [datavis_antenna_6x1_asm.step](resources/data/datavis_antenna_6x1_asm.stp)  | Gehäuse der Antenne    |    31.05.2022 |
| [datavis_antenna_6x1_asm.glb](resources/data/datavis_antenna_6x1_asm.glb)  | Gehäuse der Antenne    |    31.05.2022 |

#### Beispielhafte Beschreibung eines Ordners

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

</table>