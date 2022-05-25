[[_TOC_]]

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
| [a](resources/data/a.ffs)  | Von Tobias ausprobierte Datei - Bug bei der Darstellung gefunden    |    24.05.2022 |


## Kartesisches Koordinatensystem

<img src="resources/kugel.png" width="40%" />

## Umrechung: Polarkoordinaten → kartesische Koordinaten

<img src="resources/Koordinaten_Formeln.png" width="40%" />


## Intensität

```math
r = \sqrt[2]{ Re(\varphi)^2 + Im(\varphi)^2 + Re(\vartheta)^2 + Im(\vartheta)^2} 
```

## Richtung der Polarisation und die dazugehörige Intensität

### Phi Richtung:

```math
r_\varphi = \sqrt[2]{ Re(\varphi)^2 + Im(\varphi)^2}    
```

### Theta Richtung:

```math
r_\theta = \sqrt[2]{ Re(\vartheta)^2 + Im(\vartheta)^2}
```

## Beispielsdatensatz aus einer .ffs Datei

![Beispielsdatensatz aus einer .ffs Datei](resources/Beispielsdatensatz.png)



### Gegebene Werte

```math
\varphi = 0.000 \newline \bold{\vartheta} = 0.000 \newline Re(E_\vartheta) = -6.38457481e-04 \newline Im(E_\vartheta) = 2.62951339e-03 \newline Re(E_\varphi) = -6.38223195e-04 \newline Im(E_\varphi) = 2.62900861e-03
```

### Berechnete Werte

**Intensität**

```math
r = \sqrt[2]{ (-0,000638457481)^2 + (0,00262951339)^2 +  (-000638223195)^2 + (0,00262900861)^2 } \newline = \sqrt[2]{ 0,000000407627955 + 0,000006914340668 + 0,000000407328847 + 0,000006911686271} = 0,003826353844 
```

**Intensität (Phi)**

```math
r_\varphi = \sqrt[2]{ (-0,000638223195)^2 + (0,00262900861)^2 }  = \sqrt[2]{ 0,000000407328847 + 0,000006911686271} = 0,002705367833 
```

**Kartesische Koordinaten**

```math

x = 0,003826353844 * sin(0) * cos(0) = 0,003826353844 * 0 * 1 = 0 \newline
y = 0,003826353844 * sin(0) * sin(0) = 0,003826353844 * 0 * 0 = 0 \newline
z = 0,003826353844 * cos(0) = 0,003826353844 * 1 = 0,003826353844 
```