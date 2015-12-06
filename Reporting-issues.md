1. Go here and create a new issue:  
  https://github.com/bmaupin/motorola-boot-animations/issues

2. Include the following information in the issue:
  - `ro.product.build`
    - This will be output by the boot animation zip file log
    - You can also get it from /system/build.prop on your phone
    - A third option is to get it using an app like this one:  
      https://play.google.com/store/apps/details?id=com.jrummy.apps.build.prop.editor

  - The output of `mount | grep system`
    - This needs to be done while in Android and not in recovery mode
    - It can be done through the shell using ADB (included in the Android SDK Tools) or by using a terminal emulator like this one:  
      https://play.google.com/store/apps/details?id=jackpal.androidterm

  - The following information from _Settings_ → _About phone_:  
    (Alternatively, go to _About phone_, scroll all the way to the bottom, and take a screenshot)
    - Hardware SKU (should start with XT)
    - Android version
    - Baseband version
    - System version
    - Build number