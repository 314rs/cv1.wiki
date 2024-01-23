# CV1 Basics
## Treiberinstallation
### Windows 

1. Install Wizard für [libusb-win32](https://github.com/mcuee/libusb-win32) herunterladen. (Releases -> `zadig-***.exe` ) [Download](hhttps://github.com/mcuee/libusb-win32/releases/download/snapshot_1.2.7.3/zadig-2.8.exe)
2. Atmel avrisp Programmer verbinden.
3. zadig****.exe ausführen.
4. `Options` -> `List All Devices` aktivieren
5. `AVRISP mkII` im Dropdown auswählen.
6.  Rechts vom grünen Pfeil `libusb-win32 (v1.2.7.3)` mit den hoch/runter Pfeilen auswählen.
7. `Install Driver`

### MacOS
keine zusätzliche Treiberinstallation notwendig. (getestet mit BigSur, M1)


### Linux
wahrscheinlich wird libusb benötigt. (nicht getestet)


## Flashen der CV1

1. [Arduino IDE](https://www.arduino.cc/en/software) herunterladen.
2. Als Board `Arudino Uno` auswählen. (`Tools` -> `Board` -> `Arduino Uno`)
3. `Tools` -> `Programmer` -> `AVRISP mkII`
4. Programmer mit PC verbinden und CV1 mit Programmer verbinden
4. CV1 mit passender Spannungsquelle verbinden.
5. Hochladen mit `Sketch` -> `Upload Using Programmer`, __nicht__ über den Upload-Button.

Dokumentation und Tutorials zur Nutung der Arduino IDE gibt's im Internet en masse.

## Serielle Kommunikation und XBee
Die zwei XBee Module sind schon aufeinander programmiert. Das eigene Program kann so geschrieben werden, als wäre die serielle Schnittstelle wie bei einem original Arduino Board per USB mit dem PC verbunden. Falls der serielle Monitor der Arduino IDE nicht funktioniert, kann [PuTTY](https://www.putty.org/) benutzt werden. 

1. Connection type: Serial
2. Serial line korrekt einstellen (in der arduino IDE wird angezeigt, welche COM Ports verfügbar sind)
3. Speed ensprechend der Zeile `Serial.begin(9600);` im Code einstellen

Außerdem sind folgende Einstellungen zu empfehlen:
1. Terminal -> Line dicipline options -> Local echo -> Force on

