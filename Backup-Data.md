###Backing up your /Data
***
####Required Files
* [Android platform-tools](http://forum.xda-developers.com/showthread.php?t=2588979)
***
######Part One

* Power your Kindle **ON** and plug into **regular** cable
* In a folder of your choosing, open CMD and issue the following:  
`adb wait-for-device backup -apk -shared -all -nosystem -f backup.ab`
* You will have to confirm both a backup, and a restore on the Kindle screen

* Likewise to restore open CMD in the folder containing backup.ab and enter the following command:  
`adb restore backup.ab`