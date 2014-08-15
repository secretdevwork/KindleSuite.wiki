###Installing the HellFire ROM (Darian Branum)
[Zurück zur Startseite](https://github.com/secretdevwork/KindleSuite/wiki/deutsch)
***

####Screenshots
![HF Icon unavailable](https://lh4.googleusercontent.com/-jhbUKRJrguQ/U9e6l_7qP6I/AAAAAAAAC9I/a-PvKqB3bFI/w71-h91-no/HF.png Hellfire)   
![lockscreen unavailable](# "HellFire Lockscreen")  
![launcher unavailable](# "HellFire Home Screen")

***

####Required Files
* [HellFire ROM](http://dl.kfsowi.com/roms/hellfire/latest/hellfire.zip)
* [Android Platform-Tools](http://forum.xda-developers.com/showthread.php?t=2588979)  

***

####Description

**PENDING**

***

####Features

* **PENDING**

####Bugs  
* **PENDING**

####For the Future
* **PENDING** 

***

####Install 
######Method 1  
* Download and install the android platform-tools in the above link
* Download and unzip hellfire.zip (HellFire ROM)
* If not rooted, [root the device](https://github.com/secretdevwork/KindleSuite/wiki/Root).
* Power your Kindle **OFF** and plug it into your PC with your **FASTBOOT** cable.

Open CMD and enter the following commands ***you can copy/paste with ctrl+c/ctrl+v***

``fastboot -i 0x1949 flash system C:\path\to\hellfire.img`` ***This will take ~5 minutes***

``fastboot -i 0x1949 erase cache``

``fastboot -i 0x1949 continue``  

* ***Enjoy HellFire!***

*** 

######Method 2  
* Download and install the android platform-tools in the above link
* Download and unzip hellfire.zip (HellFire ROM)
* If not rooted, [root the device](https://github.com/secretdevwork/KindleSuite/wiki/Root).
* Plug your Kindle into your PC with your **REGULAR** cable.
* Open CMD and enter the following commands you can copy/paste with ctrl+c/ctrl+v

``adb push C:\path\to\hellfire.img /sdcard/`` ***This will take ~5 minutes***  
``adb shell``  
``su``  

* If this is the first install:

``dd if=/sdcard/hellfire.img of=/dev/block/mmcblk0p9 && reboot recovery``

* If you are updating from Beta 1:

``dd if=/sdcard/hellfire.img of=/dev/block/mmcblk0p9 && reboot``

* __If you are updating froma recent HellFire, you are now done. Ignore the remaining steps__

* When it finishes, (15 minutes max) it should automatically reboot. If this is the first time installing PLASMA, it will go to recovery where it asks to reset. Use the volume buttons to higlight factory reset and the power button to select. It will reboot to an upgrading screen, and then the setup. Set it up with your Google account.

* Open the Xposed Installer app.

* Tap ***Modules*** and then enable all of the modules on the list using the checkbox to the left of each.

* REBOOT AND ENJOY!

***

####More stuff you should read

* **PENDING**