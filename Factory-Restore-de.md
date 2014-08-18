##Auslieferungszustand des Kindle wiederherstellen
[Zurück zur Startseite](https://github.com/secretdevwork/KindleSuite/wiki/deutsch)  
![](https://github.com/secretdevwork/stuff/blob/master/pics/attentionDE.png)
####Index
`Stelle dein Kindle wiederher um Probleme zu lösen oder um das letzte Update zu installieren`
* [Wiederherstellung mit der KindleSuite (GUI)](#ks)  
* [Wiederherstellung eines funktionierenden Kindles (terminal)](#restore)  
* [Wiederherstellung eines Kindles, der nur noch in den Fastboot Modus hochfährt (terminal)](#reset)  
* [Wiederherstellung eines Kindles mit rotem Dreieck (terminal)](#softbrick)  

***
####<a name="ks"></a>Restore with KindleSuite (GUI)  
######Required Files
* [KindleSuite](https://secretdevwork.github.io/KindleSuite/)  

---

* Connect your Kindle with ADB enabled
* Open KindleSuite  
![](https://github.com/secretdevwork/stuff/blob/master/screens/Main.jpg)  
* Choose Restore  
![](https://github.com/secretdevwork/stuff/blob/master/screens/MainRestore.jpg)  
* Choose Restore .....  
![](https://github.com/secretdevwork/stuff/blob/master/screens/Restore%201.jpg)  
* Windows or your security software may ask you for confirmation, choose run/accept  
![](https://github.com/secretdevwork/stuff/blob/master/screens/Restore%202.jpg)  
* Wait until the script finished  
![](https://github.com/secretdevwork/stuff/blob/master/screens/Restore%203.jpg)  

**Done**

***
####<a name="restore"></a>Restore a functional device (terminal)  
######Required Files
* [Amazon Kindle Factory Image](https://s3.amazonaws.com/kindle-fire-updates/update-kindle-11.3.2.5_user_325001620.bin)

---
* Download **Amazon Kindle Factory Image** to your destop and rename file to **update.zip**
* Open CMD and navigate to the desktop
 * Alternatively, in Windows, on the Desktop, hold the *shift* key and right-click the empty space of the folder. Then select *open command prompt here*
* Enter the following commands:  
`adb wait-for-device`  
`adb shell su -c "chmod 777 /cache"`  
`adb shell su -c "rm -rf /cache/*"`  
`adb shell su -c "rm -rf /data/*"`  
`adb shell su -c "mkdir /cache/recovery"`  
`adb push update.zip /cache`  

* The Restore Image is very large, so be patient as it will take awhile to push the zip to **/cache**  
`adb shell su -c "echo --update_package=/cache/update.zip > /cache/recovery/command"`  
`adb reboot recovery`  

**Done**

_You can skip the next part_

* If you want to factory reset your device enter the following commands  
`adb wait-for-device`  
`adb reboot recovery`

* Use the volume keys to choose factory reset and select it with the power key

**Done**


***


####<a name="reset"></a>Restore a device only booting into fastboot mode  (terminal)

######Required Files
* [Amazon Kindle Factory Image](https://s3.amazonaws.com/kindle-fire-updates/update-kindle-11.3.2.5_user_325001620.bin)
* [Kernel](https://github.com/secretdevwork/KS3/raw/master/kindlesuite/resources/boot/11322-boot.img)
* [Recovery](https://github.com/secretdevwork/KS3/raw/master/kindlesuite/resources/recovery/11322-recovery.img)
* [GranPC's Minisystem](https://gmf.dabbleam.com/KFSOWI/minisystem_r2.img)  
* Fastboot Kabel  

---

* Download **Amazon Kindle Factory Image** to your destop and rename file to **update.zip**
* Download **GranPC's Minisystem** to your destop and rename file to **minisystem.img**
* Power of your Kindle, plug in fastbootcable. 1st into your Kindle 2nd into a usb port of your pc. Wait until you see a black background with the word **Fastboot** on your Kindle screen.
* Open CMD and navigate to the desktop
   * Alternatively, in Windows, on the Desktop, hold the *shift* key and right-click the empty space of the folder. Then select *open command prompt here*
* Enter the following commands:  
`fastboot -i 0x1949 devices`  
_If your Kindle does not get detected in Fastboot mode, install this [**driver**](https://dl-ssl.google.com//android/repository/latest_usb_driver_windows.zip). You may need to use the device manager program._  
_If your Kindle does get detected continue_  
`fastboot -i 0x1949 flash boot 11322-boot.img`  
`fastboot -i 0x1949 flash recovery 11322-recovery.img`  
`fastboot -i 0x1949 flash system minisystem.img`  
`fastboot -i 0x1949 continue`  

* **Wait** until a "booted successfully" message appears on your screen
* Now unplug the fastboot cable and plug in a normal usb cable  
`adb wait-for-device`  
`adb reboot recovery`

* Use the volume keys to choose factory reset and select it with the power key
* **Wait** until a "booted successfully" message appears on your screen  
`adb wait-for-device`  
`adb shell su -c "chmod 777 /cache"`  
`adb shell su -c "rm -rf /cache/*"`  
`adb shell su -c "rm -rf /data/*"`  
`adb shell su -c "mkdir /cache/recovery"`  
`adb push update.zip /cache`  

* The Restore Image is very large, so be patient as it will take awhile to push the zip to **/cache**  
`adb shell su -c "echo --update_package=/cache/update.zip > /cache/recovery/command"`  
`adb reboot recovery`

**Done**

***

####<a name="softbrick"></a>Restore a device stopping with red triangle during restore (terminal)  

######Required Files
* [Amazon Kindle Factory Image 11.3.2.2](https://s3.amazonaws.com/kindle-fire-updates/update-kindle-11.3.2.2_user_322095420.bin)
* [Amazon Kindle Factory Image 11.3.2.5](https://s3.amazonaws.com/kindle-fire-updates/update-kindle-11.3.2.5_user_325001620.bin)
* [Kernel](https://github.com/secretdevwork/KS3/raw/master/kindlesuite/resources/boot/11322-boot.img)
* [Recovery](https://github.com/secretdevwork/KS3/raw/master/kindlesuite/resources/recovery/11322-recovery.img)
* [GranPC's Minisystem](https://gmf.dabbleam.com/KFSOWI/minisystem_r2.img)  
* Fastboot Kabel  

---

* Download **Amazon Kindle Factory Image 11322** to your destop and rename file to **update.zip**
* Download **Amazon Kindle Factory Image 11325** to your destop and rename file to **2nd.zip**
* Download **GranPC's Minisystem** to your destop and rename file to **minisystem.img**
* Power of your Kindle, plug in fastbootcable. 1st into your Kindle 2nd into a usb port of your pc. Wait until you see a black background with the word **Fastboot** on your Kindle screen.
* Open CMD and navigate to the desktop
   * Alternatively, in Windows, on the Desktop, hold the *shift* key and right-click the empty space of the folder. Then select *open command prompt here*
* Enter the following commands:  
`fastboot -i 0x1949 devices`  
_If your Kindle does not get detected in Fastboot mode, install this [**driver**](https://dl-ssl.google.com//android/repository/latest_usb_driver_windows.zip). You may need to use the device manager program._  
_If your Kindle does get detected continue_  
`fastboot -i 0x1949 flash boot 11322-boot.img`  
`fastboot -i 0x1949 flash recovery 11322-recovery.img`  
`fastboot -i 0x1949 flash system minisystem.img`  
`fastboot -i 0x1949 continue`  

* **Wait** until a "booted successfully" message appears on your screen
* Now unplug the fastboot cable and plug in a normal usb cable  
`adb wait-for-device`  
`adb reboot recovery`  

* Use the volume keys to choose factory reset and select it with the power key
* **Wait** until a "booted successfully" message appears on your screen  
`adb wait-for-device`  
`adb shell su -c "chmod 777 /cache"`  
`adb shell su -c "rm -rf /cache/*"`  
`adb shell su -c "rm -rf /data/*"`  
`adb shell su -c "mkdir /cache/recovery"`  
`adb push update.zip /cache`  

* The Restore Image is very large, so be patient as it will take awhile to push the zip to **/cache**  
`adb shell su -c "echo --update_package=/cache/update.zip > /cache/recovery/command"`  
`adb reboot recovery`  

* Wait until your Kindle boots to the language selection screen and power it off

* Plug in Fastboot cable and boot into fastboot mode

* Rename **update.zip** into **1st.zip** and rename **2nd.zip** into **update.zip**  
* 
`fastboot -i 0x1949 devices`  
`fastboot -i 0x1949 flash boot 11322-boot.img`  
`fastboot -i 0x1949 flash system minisystem.img`  
`fastboot -i 0x1949 continue`  

* **Wait** until a "booted successfully" message appears on your screen
* Now unplug the fastboot cable and plug in a normal usb cable  
`adb wait-for-device`  
`adb shell su -c "chmod 777 /cache"`  
`adb shell su -c "rm -rf /cache/*"`  
`adb shell su -c "rm -rf /data/*"`  
`adb shell su -c "mkdir /cache/recovery"`  
`adb push update.zip /cache`  

* The Restore Image is very large, so be patient as it will take awhile to push the zip to **/cache**  
`adb shell su -c "echo --update_package=/cache/update.zip > /cache/recovery/command"`  
`adb reboot recovery`  

**Done**