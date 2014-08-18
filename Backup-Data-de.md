##Sicherung und Wiederherstellung deiner Apps
[Zurück zur Startseite](https://github.com/secretdevwork/KindleSuite/wiki/deutsch)  
![](https://github.com/secretdevwork/stuff/blob/master/pics/attentionDE.png)
####Index
`Sichere deine Apps vor einer Wiederherstellung des Auslieferungszustand um deine App Daten zu sichern`
* [Sicherung deiner Apps (terminal)](#backup)  
* [Wiederherstellung deiner Apps (terminal)](#restore)  

***
#####<a name="backup"></a>Sicherung deiner Apps (terminal)

* Schalte deinen Kindle ein und schließe ihn nun mit dem normalen USB-Kabel (das was Amazon mitgeliefert hat) an deinen Computer an.
* Leg jetzt den Ordner an, in dem du das Backup speichern möchtest oder, falls schon geschehen, gehe in selbigen und starte die Kommandozeile von hier aus (Shift + Rechtsklick in den Ordner und dann auf Eingabeaufforderung von hier aus starten).
* Gebe nun folgenden Befehl ein:  
`adb wait-for-device backup -apk -shared -all -nosystem -f backup.ab`
* In der Kommandozeile sollte nun auf Englisch der Hinweis erscheinen, dass du deinen Kindle entsperren und die Sicherung bestätigen sollst, dem ist Folge zu leisten. Zusätzlich kannst du die Sicherung noch mit einem Passwort versehen.
* Nun noch auf Sicherung Ausführen drücken und je nachdem wie viele Apps zu sichern sind, gemütlich einen Kaffee trinken gehen.

#####<a name="restore"></a>Wiederherstellung deiner Apps (terminal)

* Um die Sicherung wiederherzustellen musst du dasselbe machen, wie bei der Sicherung, nur das der Befehl diesmal folgender ist:  
`adb restore backup.ab`