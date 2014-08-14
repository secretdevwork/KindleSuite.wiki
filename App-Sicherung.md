###Sicherung und Wiederherstellung deiner Apps
***
####Benötigte Dateien:
* [Android Platform-Tools](http://forum.xda-developers.com/showthread.php?t=2588979)
***
######Schritt 1: die Sicherung

* Schalte deinen Kindle ein und stelle sicher, dass die ADB-Option aktiviert ist (zu finden in den Kindle-Einstellungen unter dem Punkt 'Gerät').
* Schließe ihn nun mit dem normalen USB-Kabel (das was Amazon mitgeliefert hat) an deinen Computer an.
* In a folder of your choosing, open CMD and issue the following:  
`adb wait-for-device backup -apk -shared -all -nosystem -f backup.ab`
* You will have to confirm both a backup, and a restore on the Kindle screen

######Schritt 2: die Wiederherstellung

* Likewise to restore open CMD in the folder containing backup.ab and enter the following command:  
`adb restore backup.ab`