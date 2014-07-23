#Rooting the KFSOWI
***
####Required Files
* [Android platform-tools](http://forum.xda-developers.com/showthread.php?t=2588979)
* [KindleSuite](http://secretdevwork.github.io/KindleSuite/)
***
######Part One

* Download and install the android tools in the above link
* Download and unzip Kindlesuite to a convenient location
* Open CMD and navigate to the KindleSuite folder
   * Alternatively, in Windows, open the KindleSuite folder, hold the *shift* key and right-click the empty space of the folder. Then select *open command prompt here*
* Connect your Kindle to your PC ***make sure ADB debugging is enabled***
* In the CMD window, type the following:
`adb devices` and hit enter
* If the CMD window returns a serial number below `list of attached devices` proceed to **part 2**, otherwise proceed to **part 1(a)**
***
######Part One(a)

* Download and install the Kindle ADB drivers [here](http://kindle-sdk.s3.amazonaws.com/2ba63011a73a0a0d0f35e001696677ec92a825cb.zip)
* Open the Windows Device Manager
* With the Kindle powered on and plugged in look for 'kindle' in the device manager, and under that option, right-click adb driver and select "update Driver"
* In the pop-up window, select "browse", then "pick from list"
* In the list that populates, look for and re-install the **ADB Composite Driver**
***
######Part Two

* Follow Part One steps 1-3 to open a CMD window inside the KindleSuite folder.
* Power **off** your kindle and plug into PC with your **fastboot** cable
* In CMD type the following:
     `fastboot -i 0x1949 devices`
* Similarly to part one, if `fastboot devices` lists a serial number, proceed to **part 3**
* If `fastboot devices` does not list a serial number, repeat **part 1(a)** steps 2-5 then proceed to part 3
***
######Part Three

* Power your kindle **off** and plug it into your PC with the **fastboot** cable
* in CMD enter the following command:
      `adb shell grep incremental /system/build.prop`
* 
######Part Four

* Follow Part One steps 1-4 to open a CMD window inside the KindleSuite folder, and plug your Kindle in.
* Enter the following commands, ensuring each one is successful before proceeding to the next.

`adb push .\resources\root\exploit /data/local/tmp`

`adb push .\resources\root\su /data/local/tmp`

`adb push .\resources\root\rootme.sh /data/local/tmp`