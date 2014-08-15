##Frequently Asked Questions
[Zurück zur Startseite](https://github.com/secretdevwork/KindleSuite/wiki/deutsch)


####Index

* [The CMD screen appears to be frozen](#drivers)  
* [The CMD is screen stuck on ***waiting-for-device***](#drivers)  
* [My Kindle only says ***Booted Successfully***](#drivers)  
* [My screen flips 180º when long-pressing home screen (Landscape mode)](#flipScreen)  

---

#####<a name="drivers"></a>Driver Problem
######Symptoms:  
* CMD is just sitting there
* CMD is stuck on ***waiting-for-device***
* My Kindle is stuck on the ***Booted Successfully*** screen

######Solution:  
* Open the Windows Device Manager with the Kindle plugged in  
* Find ***Kindle*** in the device list  
* Right-Click ***ADB Driver*** (beneath Kindle)  
* Select update driver  
* In the Pop-up window select Browse  
* Select Pick-from-list  
* Find and select ***ADB Composite***  
* Re-install this driver  

* **Once this is done try the mod you were attempting again and it should work**

![step 1](http://dl.kfsowi.com/howto_driver/1.PNG "Step 1")  
![step 2](http://dl.kfsowi.com/howto_driver/2.PNG "Step 2")  
![step 3](http://dl.kfsowi.com/howto_driver/3.PNG "Step 3")  
![step 4](http://dl.kfsowi.com/howto_driver/4.PNG "Step 4")  
![step 5](http://dl.kfsowi.com/howto_driver/5.PNG "Step 5")  
![step 6](http://dl.kfsowi.com/howto_driver/6.PNG "Step 6")  
![step 7](http://dl.kfsowi.com/howto_driver/7.PNG "Step 7")  
![step 8](http://dl.kfsowi.com/howto_driver/8.PNG "Step 8")  
![step 9](http://dl.kfsowi.com/howto_driver/9.PNG "Step 9")  

***

#####<a name="flipScreen"></a>Screen flips 180º when long-pressing home screen (Landscape mode)

######Solution:

This is an Amazon bug. The easiest option to solve this issue is to download a ***rotation control*** app.  
We recommend [this one](https://play.google.com/store/apps/details?id=bong.android.androidlock)

***
