1. Unlock bootloader (if it hasn't been unlocked yet)  
  Note: this only needs to be done one time for each phone
  1. Enable developer options  
    _Settings_ → _About phone_ → tap _Build number_ 7 times. You should see the message: "You are now a developer!"

  2. Enable OEM unlock  
    _Settings_ → _Developer options_ → check _Enable OEM unlock_

  3. Follow instructions here:  
    https://motorola-global-portal.custhelp.com/app/standalone/bootloader/unlock-your-device-a

2. Install a custom recovery for your phone (if you don't already have one installed)
  1. You need the Android fastboot command line tool. The easiest way to get this is to install the Android SDK Tools:  
    https://developer.android.com/sdk/index.html#Other

  1. Download a compatible custom recovery for your phone
    - Moto G 2015  
      http://forum.xda-developers.com/2015-moto-g/orig-development/twrp-twrp-moto-g-2015-t3170537

    - Moto G 2014  
      http://forum.xda-developers.com/moto-g-2014/orig-development/recovery-twrp-2-8-2-0-touch-recovery-t2979149

    - Moto G 2014 LTE  
      http://forum.xda-developers.com/moto-g-lte/orig-development/recovery-twrp-2-8-6-0-touch-recovery-t3088800

    - Moto G 2013  
      http://forum.xda-developers.com/moto-g/development/recovery-twrp-2-8-2-0-touch-recovery-t2980621

    - Moto G 2013 LTE  
      http://forum.xda-developers.com/moto-g/4g-development/collection-somcom3xs-experimental-corner-t2996266

  2. Install the custom recovery
    1. Boot to fastboot mode  
      Power off the phone, press and hold volume down button, press power button, hold both for about 4 seconds and then let go

    2. Flash the custom recovery  
      `sudo /path/to/android-sdk-linux/platform-tools/fastboot flash recovery twrp-2.8.7.0.-falcon_STOCK_NOTHEME.img`

3. Download the desired boot animation  
  https://github.com/bmaupin/motorola-boot-animations/releases

4. Copy the boot animation zip file to the phone (either internal storage or the SD card)

5. Boot to recovery mode
  1. Boot to fastboot mode  
    Power off the phone, press and hold volume down button, press power button, hold both for about 4 seconds and then let go

  2. Boot to recovery mode  
    Note: recovery mode may be a little slow to load, just wait a minute or two and it should load
    - Moto G 2015
      1. Press volume down until you see _RECOVERY MODE_
      2. Press the power button

    - Moto G 2013/2014
      1. Press volume down and select _Recovery_
      2. Press the volume up button

  3. If you get to a screen that says "No command"
    1. Press and hold the power button for 2-3 seconds
    2. Without releasing power button, press volume up button and release the volume up button
    3. Release the power button

6. Flash the boot animation
  1. Tap _Install_
  2. At the top tap _Storage_ and change to the storage where you copied the boot animation zip file
  3. Scroll down and tap the boot animation zip file
  4. At the bottom swipe to confirm
  5. The log at the top should show the value of `ro.product.build`. Make note of it in case you have any problems
  5. Check the log at the top for any errors
  6. Tap _Reboot System_

7. If you run into problems *after* flashing the boot animation, report them here: [Reporting issues](https://github.com/bmaupin/motorola-boot-animations/wiki/Reporting-issues)