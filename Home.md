# CV1 Basics
## Treiberinstallation
### Windows 

1. Install Wizard für [libusb-win32](https://github.com/mcuee/libusb-win32) herunterladen. [Download](https://github.com/mcuee/libusb-win32/releases/download/snapshot_1.2.7.3/zadig_2.7.exe)
2. Atmel avrisp Programmer verbinden.
3. zadig_2.7.exe ausführen.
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
