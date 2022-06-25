[[_TOC_]]


## Testumgebung

Die Testumgebung besteht wie die Produktionsumgebung aus einem Android-Gerät. Das File-System des Gerätes dient zum Import der Daten.
Zum Auslesen von Log-Daten oder Messwerten wird Android Studio verwendet.

Genutzte Android Geräte:
- Tassilo: Xiaomi Mi 9 
  - **OS:** MIUI Global 12.0.4 **Version** 10 QKQ1

- Stefan: Huawei P30
  - **OS:** EMUI 12.0.0 **Version** 11 
 
- Leo: Samsung M51
  - **OS:** One UI 4.1 **Android Version** 12



### Testdokument

[Testdokument](resources/systemtest/Systemtest%20Testf%C3%A4lle.pdf)

- [Protokoll Tassilo](resources/systemtest/ub9_Tests%20_Tassilo.docx)


### End-to-End Test

![Systemtest](resources/diagrams/Systemtest.drawio.png)

### Gefundene Fehler

**TestID #5:** [Große Metadaten werden nicht eingelesen](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/128) 
> Metadaten wurden zur Interpretation einem Worker übergeben. In manchen Fällen war der Output des Workers größer als 10kb was zu einem Fehler führt. 
> **FIXED**


**TestID** [Crash nach Zurückgehen aus Filepicker ohne Dateiauswahl](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/129)
> Bei der Import eines Ordners/Datei 

**TestID** [Crash to Main](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/129)
> Crash bei

> **TestID** [Crash to Main](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/129)
> Crash bei

> **TestID** [Crash to Main](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/issues/129)
> Crash bei
> 