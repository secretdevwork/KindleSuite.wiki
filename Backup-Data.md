##Backup and restore your Apps
[Back to startpage](https://github.com/secretdevwork/KindleSuite/wiki/english)  
####Index
`Backup your Apps before a factory restore to safe your app data`
* [Backup (terminal)](#backup)  
* [Restore (terminal)](#restore)  

***
#####<a name="backup"></a>Backup (terminal)

* Power your Kindle **ON** and plug into **regular** cable
* In a folder of your choosing, open CMD and issue the following:  
`adb wait-for-device backup -apk -shared -all -nosystem -f backup.ab`
* You will have to confirm both a backup, and a restore on the Kindle screen

* Likewise to restore open CMD in the folder containing backup.ab and enter the following command:  
`adb restore backup.ab`

#####<a name="restore"></a>Restore (terminal)

* For the restore open CMD within the folder of your backup and run the following:  
`adb restore backup.ab`