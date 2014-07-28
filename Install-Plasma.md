ROM: Kindle-Plasma BETA 2
-------------

This is ROM I have created for the Kindle Fire HD 2nd Generation. (KFSOWI)
It is meant as a successor to Kindle-Water which I have discontinued because it can potentially fry your device.

NOW IN BETA!

Anyway...
FEATURES:

•SMART LAUNCHER
•AOSPISH LOCKSCREEN! (READ THE MORE STUFF SECTION AT THE BOTTOM)
•AOSP Settings
•As always, lock creen ads disabled
•MUCH Easier setup
•Performance on-par with Kindle-ICE ( +Colton DRG )
•Wallpapers
•Widgets
•Google Services/Play
•NO AMAZON STUFF

BUGS: (No deal breakers)
•The notification drawer is really bugged. Should not interfere with usagE
•Says "My Kindle" in top left (My cohorts and I are working on it)
•FireOS based

WHAT TO EXPECT IN THE FUTURE:
•More features
•Bug Fixes
•I'm taking feature requests

INSTALLATION: (I take no responsibility for bricked devices. It won't brick if you do this correctly, however)

INSTALLER/UPDATER APP COMING SOON TO MAKE THIS MUCH EASIER!

1. Download plasma_bx.IMG below ONTO YOUR KINDLE!!!

Rooted? Good. Continue.
If not, root the device. Its not that hard. Look at the guides in this community.

2. Download Terminal Emulator from whatever app store you are using onto your kindle. If you have just rooted I have a link to the apk below. Install it. 3rd party apps needs to be enabled in settings.

3. Launch Terminal Emulator. Then put in these lines EXACTLY AS THEY ARE TYPED one at a time hitting enter between each and excluding the quotes:

"su"

•If this is the first install:
"dd if=/sdcard/download/plasma_b2.img of=/dev/block/mmcblk0p9 && reboot recovery"

•If you are updating from Beta 1:
" dd if=/sdcard/download/plasma_b2.img of=/dev/block/mmcblk0p9 && reboot"

(If you are updating froma recent PLASMA, you are now done. Ignore the remaining steps)

4. When it finishes, (15 minutes max) it should automatically reboot. If this is the first time installing PLASMA, it will go to recovery where it asks to reset. Wipe it, and it will reboot to an upgrading screen, and then the setup. Set it up with your Google account.

5. After you set it up, BEFORE YOU DO ANYTHING navigate to the UDN app. Its in the app drawer. If you do anything else, you will get stuck.

6. Set up UDN so that you can get the aosp navbar to appear with a swipe up from the bottom, or whatever is most comfortable to you.

7. Use the newly configured navbar to navigate to the Xposed Installer app.

8. Tap "Modules" and then check the box of all the modules on the list.

9. REBOOT AND ENJOY!