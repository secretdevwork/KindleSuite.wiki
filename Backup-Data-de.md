###Sicherung und Wiederherstellung deiner Apps
***
####Benötigte Dateien:
* [Android Platform-Tools](http://forum.xda-developers.com/showthread.php?t=2588979)
***
######Schritt 1: die Sicherung

* Schalte deinen Kindle ein und stelle sicher, dass die ADB-Option aktiviert ist (zu finden in den Kindle-Einstellungen unter dem Punkt 'Gerät').
* Schließe ihn nun mit dem normalen USB-Kabel (das was Amazon mitgeliefert hat) an deinen Computer an.
* Leg jetzt den Ordner an, in dem du das Backup speichern möchtest oder, falls schon geschehen, gehe in selbigen und starte die Kommandozeile von hier aus (Shift + Rechtsklick in den Ordner und dann auf Eingabeaufforderung von hier aus starten).
* Gebe nun folgenden Befehl ein:  
`adb wait-for-device backup -apk -shared -all -nosystem -f backup.ab`
* In der Kommandozeile sollte nun auf Englisch der Hinweis erscheinen, dass du deinen Kindle entsperren und die Sicherung bestätigen sollst, dem ist Folge zu leisten. Zusätzlich kannst du die Sicherung noch mit einem Passwort versehen.
* Nun noch auf Sicherung Ausführen drücken und je nachdem wie viele Apps zu sichern sind, gemütlich einen Kaffee trinken gehen.

######Schritt 2: die Wiederherstellung

* Um die Sicherung wiederherzustellen musst du dasselbe machen, wie bei der Sicherung, nur das der Befehl diesmal folgender ist:  
`adb restore backup.ab`