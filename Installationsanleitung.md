[[_TOC_]]

> Es gibt **zwei Wege** die datavis App zu installieren. **Direkt über die APK** oder **mit der Entwicklungsumgebung Android Studio**.

# Disclaimer
Die Screenshots stammen von einem Samsung Galaxy M52 5G. Sie erheben keinen Anspruch auf Aktualität oder Richtigkeit bei anderen Modellen! Der Vorgang zur Installation ist bei allen Android Smartphones ähnlich. Die hier beschriebene Installation ist jedoch nur für das oben genannte Modell verbindlich.

# Direkt über die APK (Empfohlen)
## Bedingungen

- Android Smartphone
- Android Version 9 oder höher
- datavis App auf das Smartphone heruntergeldaden

## Schritt für Schritt Anleitung

### 1. Öffnen der .apk Datei

Mithilfe des Dateiexplorers des Smartphones kann die .apk Datei aufgefunden werden. Der nächste Schritt ist, die App zu öffnen.

### 2. Apps aus unbekannten Quellen installieren

Android Smartphones erlauben das installieren von Apps lediglich aus authorisierten Quellen. Der Dateiexplorer gehört nicht dazu. Deshalb muss dies explizit erlaubt werden.

<img src="resources/installationscreens/preunbekannteapps.jpeg" width="200"  />

<img src="resources/installationscreens/unbekannteapps.jpeg" width="200"  />

### 3. Erneutes Öffnen der .apk Datei und installieren

Öffnet man die App nun erneut, sollte die Installation reibungslos funktionieren.
Klicken Sie hierzu einfach, nachdem sie auf die App geklickt haben, auf "Installieren"

<img src="resources/installationscreens/installieren.jpeg" width="200"  />

# Mit der Entwicklungsumgebung Android Studio

## Bedingungen

- Android Studio auf dem PC installiert
- datavis Projekt importiert / Repository geklont
- Smartphone per Kabel mit dem PC verbunden

## Schritt für Schritt Anleitung

### 1. Zugriff auf Telefondaten

Beim Anschließen des Smartphones an den PC erscheint auf dem Smartphone die Meldung "Zugriff auf Telefondaten erlauben". Das muss zugelassen werden.

<img src="resources/installationscreens/zugriffzulassen.jpeg" width="200"  />

### 2. Entwickleroptionen aktiviert

Um die App nun via Entwicklungsumgebung zu installieren, muss der Entwicklermodus aktiviert werden. Hier hat jedes Smartphonemodell eine eigene Vorgehensweise. Schauen sie hierzu z.b. in der nachfolgenden Quelle nach. 

https://www.heise.de/tipps-tricks/Android-Entwickleroptionen-aktivieren-deaktivieren-4041510.html

<img src="resources/installationscreens/Entwickleroptionen.jpeg" width="200"  />

### 3. USB-Debugging aktiviert

Nach dem der Entwicklermodus aktiviert ist sollte in den Einstellungen des Smartphones ein neuer Tab erscheinen "Entwickleroptionen". Öffnen Sie diesen und aktivieren die Einstellung "USB-Debugging".

<img src="resources/installationscreens/usbdebugging.jpeg" width="200"  />

### 4. App installieren

Android Studio sollte nun das Gerät erkannt haben. Jetzt kann die App mit dem grünen Pfeil installiert werden.

<img src="resources/installationscreens/androidstudioinstall.png" width="200"  />

