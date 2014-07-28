#Installing the Plasma ROM (Ben Valle)
***

####Screenshots
![lockscreen](https://lh5.googleusercontent.com/-xQxD3kPT6pQ/U9ac72cO7gI/AAAAAAAAAXs/zRLSQtz1dsw/w468-h293-no/14+-+1 "Plasma Lockscreen")
![launcher](https://lh6.googleusercontent.com/-AqaiDqwAR94/U9ac70n0Z8I/AAAAAAAAAXw/7_SE8BNc5Co/s800/14+-+2 "Plasma Home Screen")
####Required Files
* [Plasma ROM](https://drive.google.com/file/d/0B0MtKyW31T-BYXRoS2hlY043Mlk/edit?usp=sharing)
* [Terminal Emulator](https://docs.google.com/file/d/0B0MtKyW31T-BOE81UXNsYVl3dkk/edit?usp=docslist_api)

***
####Description
This is ROM I have created for the Kindle Fire HD 2nd Generation. (KFSOWI)
It is meant as a successor to Kindle-Water which I have discontinued because it can potentially fry your device.

NOW IN BETA!
***

####Features

* Smart Launcher
* AOSP(ish) Lockscreen **Read the more stuff section at bottom**
* AOSP Settings
* As always, lockscreen ads disabled
* **Much** Easier setup
* Performance on-par with Kindle-ICE ( +Colton DRG )
* Wallpapers
* Widgets
* Google Services/Play
* ___NO AMAZON STUFF___

####Bugs (No deal breakers)
* The notification drawer is really bugged. Should not interfere with usagE
* Says "My Kindle" in top left (My cohorts and I are working on it)
* FireOS based

####For the Future
* More features
* Bug Fixes
* I'm taking feature requests  

***

####Install 
#####(I take no responsibility for bricked devices. It won't brick if you do this correctly, however)

* Download and install the android tools in the above link
* Download plasma_bx.IMG below ONTO YOUR KINDLE!!!
* If not rooted, root the device. Its not that hard. Look at the guides in this community.
* Download Terminal Emulator from whatever app store you are using onto your kindle. If you have just rooted I have a link to the apk above. Install it. 3rd party apps needs to be enabled in settings.
* Launch Terminal Emulator. Then put in these lines **EXACTLY AS THEY ARE TYPED** one at a time hitting enter between each

``su``  
* If this is the first install:

``dd if=/sdcard/download/plasma_b2.img of=/dev/block/mmcblk0p9 && reboot recovery``

* If you are updating from Beta 1:

``dd if=/sdcard/download/plasma_b2.img of=/dev/block/mmcblk0p9 && reboot``

* __If you are updating froma recent PLASMA, you are now done. Ignore the remaining steps__

* When it finishes, (15 minutes max) it should automatically reboot. If this is the first time installing PLASMA, it will go to recovery where it asks to reset. Wipe it, and it will reboot to an upgrading screen, and then the setup. Set it up with your Google account.

* After you set it up, __BEFORE YOU DO ANYTHING__ navigate to the UDN app. Its in the app drawer. If you do anything else, you will get stuck.

* Set up UDN so that you can get the aosp navbar to appear with a swipe up from the bottom, or whatever is most comfortable to you.

* Use the newly configured navbar to navigate to the Xposed Installer app.

* Tap ***Modules*** and then check the box of all the modules on the list.

* REBOOT AND ENJOY!

***

####More stuff you should read

* We now have an aospish lock screen because of the new launcher. In settings, set lock screen type to none and activate the SL lock screen in Smart Launcher prefs.
* Activate the moonshine icon pack in SL prefs because the default one is fugly.
* Apex launcher is removed in this version so back up your Apex desktop layout before the install and after the install download Apex from the play store and restore your layout if you don't like SL.﻿


