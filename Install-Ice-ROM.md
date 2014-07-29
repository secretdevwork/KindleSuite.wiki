#Installing the Ice ROM (Colton DRG)
***

####Screenshots
![lockscreen screenshot unavailable](# "Plasma Lockscreen")  
![launcher screenshot unavailable](# "Plasma Home Screen")

***

####Required Files
* [Ice ROM](http://goo.gl/fHYwsg)
* [Android Platform-Tools](http://forum.xda-developers.com/showthread.php?t=2588979)

***

####Description
This is Ice, an Android ROM for the 2013 Amazon Kindle Fire HD (KFSOWI / Soho). It is based upon Amazon FireOS, and runs Android 4.2.2. 

This software should NEVER be flashed on ANY device outside of the Amazon Kindle Fire HD (2013). Please make sure this is your device before proceeding. 

This involves changing system files. This means it may permanently mess up your device, rendering it unusable. I do not take any responsibility should this occur. You are on your own. 

Ice ROM Alpha 2! Even though it is an Alpha, it is pretty stable and everything seems to work! This is based on stock FireOS 11.3.2.2. Ice is designed to get as close to AOSP as we possibly can with the Kindle in it's current development state. It does everything in it's power to bring the cleanest Android experience possible to the Kindle. Ice is a great ROM for all purposes! 

NOW IN BETA!
***

####Features

* Android 4.2.2 
* Based on FireOS 11.3.2.2 
* AOSP Settings 
* AOSP Clock, Calendar, Email, Calculator, and Launcher 
* Firefox Web Browser 
* Open Superuser (pre-rooted!) 
* AOSP / Google Keyboard 
* Google Play Store 
* Google Plus 
* Google Now (Voice Search requires external mic) 
* Most Amazon Rubbish Removed 
* BusyBox 
* ADB Over WiFi 
* Tablet UI Mod 

**Think we should add a feature? Request it: colton@kfsowi.com**  
***

####Bugs  
* After selecting your language at first boot, it takes a long time to progress to the next screen -- Just wait a couple minutes. 
* Screen stays black instead of continuing to the homescreen after completion of the first boot setup -- Easy workaround: Pull down the notification drawer a bit to activate the navigation bar, then press home. 
* Launcher flips when trying to move a widget or app in landscape mode -- This is an Amazon issue... Portrait mode works fine, or you can disable auto-rotate temporarily to workaround this bug. 
* Occasionally Google Apps crash with an error about Google Play Services -- This may actually be an issue with Android. It is rare, so just restart the app. 
* WiFi button in notification pulldown causes SystemUI to crash/restart and doesn't actually do anything -- Not much you can do... We will look into it. 
* Help button in notification pulldown does nothing -- If you need the help button you probably shouldn't be flashing this. 
* Status bar looks a bit bugged at times -- This is partially a side effect of Tablet UI fix, but it also has to do with the Kindle having a flat out stupid, broken SystemUI. 
* Lock screen bar (for unlocking) is a bit hidden behind the edge of the screen -- This is a side effect of tablet UI fix. If you find the tab that is on the right edge of the screen, you can drag from the tab on that edge to unlock it. 
* Lock screen has a plus button for adding widgets, but they don't actually work. 
* Device Administrators don't seem to work -- We are looking into this and we will try to have a solution or workaround available as soon as possible! 
* Facebook and possibly some other apps will not install -- If you copy a Facebook APK to /system/app, you can get it running. We know this is not optimal, but it is a workaround 
* Users reported crashing, freezing, and even failure to boot when using languages with non-latin character sets, such as Korean. -- We have no workaround, but we will look into a solution. 

**Found a bug we didn't mention? Report it: colton@kfsowi.com**

####For the Future
* More features
* Bug Fixes
* I'm taking feature requests  

***

####Install 
#####(I take no responsibility for bricked devices. It won't brick if you do this correctly, however)

* Download and install the android platform-tools in the above link
* Download and unzip ice-a2.zip (Ice ROM)
* If not rooted, [root the device](https://github.com/secretdevwork/KindleSuite/wiki/Root).
Open CMD and enter the following commands ***you can copy/paste with ctrl+c/ctrl+v***

``adb push C:\path\to\ice-a2.img /sdcard/`` ***This will take ~5 minutes***

``adb shell``

``su`` 
 
* If this is the first install:

``dd if=/sdcard/download/ice-a2.img of=/dev/block/mmcblk0p9 && reboot recovery``

* If you are updating from alpha 1:

``dd if=/sdcard/download/ice-a2.img of=/dev/block/mmcblk0p9 && reboot``

* __If you are updating from a recent Ice, you are now done. Ignore the remaining steps__

* When it finishes, (15 minutes max) it should automatically reboot. If this is the first time installing PLASMA, it will go to recovery where it asks to reset. Use the volume buttons to higlight factory reset and the power button to select. It will reboot to an upgrading screen, and then the setup. Set it up with your Google account.

* After you set it up, __BEFORE YOU DO ANYTHING__ navigate to the UDN app. Its in the app drawer. If you do anything else, you will get stuck.

* Set up UDN so that you can get the aosp navbar to appear with a swipe up from the bottom, or whatever is most comfortable to you.

* Use the newly configured navbar to navigate to the Xposed Installer app.

* Tap ***Modules*** and then enable all of the modules on the list using the checkbox to the left of each.

* REBOOT AND ENJOY!

***

####More stuff you should read

Note: You only have to wipe data when switching from a different ROM! Upgrading Ice does not require you to wipe your data! If you are upgrading from an older version of Ice, you can skip step 4.

WARNING: Only wipe data after flashing Ice. If you wipe before you flash, you may cause a bug with your internal storage that will prevent you from flashing Ice!


