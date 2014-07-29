###Factory Restoring the KFSOWI

***

####Required Files
* [Android platform-tools](http://forum.xda-developers.com/showthread.php?t=2588979)
* [Amazon Kindle Factory Image](https://s3.amazonaws.com/kindle-fire-updates/update-kindle-11.3.2.4_user_324002520.bin)

***

######Part One

* Download **Amazon Kindle Factory Image** to your destop and rename file to **update.zip**
* Open CMD and navigate to the desktop
   * Alternatively, in Windows, on the Desktop, hold the *shift* key and right-click the empty space of the folder. Then select *open command prompt here*
* Enter the following commands:

`adb shell su -c "chmod 777 /cache"`

`adb shell su -c "rm -rf /data/*"`

`adb push update.zip /cache`

`adb shell su -c "echo --update_package=/cache/update.zip > /cache/recovery/command"`

`adb reboot recovery`

* The Restore Image is very large, so be patient as it will take awhile to push the zip to **/cache** 