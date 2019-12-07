* [DEX file format](http://elinux.org/images/d/d9/A_deep_dive_into_dex_file_format--chiossi.pdf)

### Useful ADB commmands
also see [here](https://github.com/cesards/AndroidShell)

* [Using the service command](http://ktnr74.blogspot.co.il/2014/09/calling-android-services-from-adb-shell.html)

* Screen shot
```
adb shell screencap -p > screen.png
```

* Clear package data
```
adb shell pm clear <package name>
```

* Get the Android Device ID:
```
shell@cancro:/ $ settings get secure android_id                                
50543e327b1d31f7
```

* [Updating frameworks](http://stackoverflow.com/questions/13971195/modify-java-code-in-framework-jar)
```
smali -o classes.dex frameworkSmaliDirectory
zip framework.jar classes.dex
adb shell mount -o rw,remount /system
adb push framework.jar /system/framework/
```



### ART
* [ART and Dalvik - Google documentation](https://source.android.com/devices/tech/dalvik/configure.html)

* [ART Quick Compiler](https://hkg15.pathable.com/static/attachments/112245/1423579925.pdf?1423579925)
Information about ART and AARCH64 (64 bit ARM port)

* [Dalvik and ART](http://newandroidbook.com/files/Andevcon-ART.pdf)

* [ARTHook thesis](https://www.infsec.cs.uni-saarland.de/uploads/2016/04/arthook_thesis.pdf)

* [ARTDroid](http://ceur-ws.org/Vol-1575/paper_10.pdf)


### Android OS

* [Android graphics system internals](https://mathias-garbe.de/files/introduction-android-graphics.pdf)

* [[XMPP GCM protocol]]

* [[Sending 4000 bytes in GCM]]

* remount system as read/write
```
mount -o remount,rw /system
```

* Extract APK from device:
  * Get the package name `pm list packages yala`
  * Get the package path `pm path <package-name>`
  * Pull the APK: `adb pull <package-path>`


### App development
* [Enable TLS 1.2 on Android 4.4 API 19 using Google Play Services](https://blog.dev-area.net/2015/08/17/protect-your-android-app-against-ssl-exploits/)

* [Get contact information from contact app](https://developer.android.com/training/basics/intents/result.html)
  * [Get email and phone number](http://stackoverflow.com/questions/3044545/get-contact-info-from-android-contact-picker)
  * [Get email and phone number another way](https://code.tutsplus.com/tutorials/android-essentials-using-the-contact-picker--mobile-2017)

* [Materialize your app](https://github.com/antoniolg/MaterializeYourApp)

* [Send SMS](https://www.tutorialspoint.com/android/android_sending_sms.htm)

* [Better android development with RxJava](https://www.codevate.com/blog/13-better-android-software-development-mvvm-with-rxjava)

* [Using Rx-Java](http://blog.stablekernel.com/replace-asynctask-asynctaskloader-rx-observable-rxjava-android-patterns/)

* [Android development with Square's Flow](https://medium.com/square-corner-blog/simpler-android-apps-with-flow-and-mortar-5beafcd83761#.69py5pij6)
  * [Square mortar and Square flow example](https://github.com/bytehala/flow-mortar-gradle-example)
  * [Custom views instead of fragments](https://medium.com/square-corner-blog/advocating-against-android-fragments-81fd0b462c97#.dvmbe0x4e)

* [Background processing](http://www.vogella.com/tutorials/AndroidBackgroundProcessing/article.html)

* [[Building]]

* [Anvil - programmatic layout](http://trikita.co/anvil/)

* [Litho - programmatic layout (facebook)[http://fblitho.com/]

### Reverse engineering

[[smali]]

### Internals

* [Graphics subsystem in detail](https://mathias-garbe.de/files/introduction-android-graphics.pdf)

* [Binder IPC](https://events.linuxfoundation.org/images/stories/slides/abs2013_gargentas.pdf)
and [more Binder](http://elinux.org/Android_Binder)

* [Using Binder from C++](https://github.com/gburca/BinderDemo)

### Android TrafficStats
* `NetworkStatsManager` seems to be the new official [api](https://developer.android.com/reference/android/app/usage/NetworkStatsManager.html)

* [kernel overview](https://source.android.com/devices/tech/datausage/kernel-overview.html)

* [description of traffic stats](http://agolovatyuk.blogspot.co.il/2012/04/android-traffic-statistics-inside.html)

* [interpreting /proc/net/xt_qtaguid/stats](http://stackoverflow.com/questions/15163549/interpreting-android-xt-qtaguid-stats)
* System services tags `https://android.googlesource.com/platform/frameworks/base/+/master/core/java/android/net/TrafficStats.java`

```
acct_tag_hex is a socket tag
Lines with cnt_set==0 are for background data
Lines with cnt_set==1 are for foreground data
```



* [Android CPP code that reads the proc/net/ file](https://android.googlesource.com/platform/frameworks/base/+/master/core/jni/android_net_TrafficStats.cpp)



[reference documentation](http://developer.android.com/reference/android/net/TrafficStats.html#getMobileRxBytes())

[native code source](https://github.com/android/platform_frameworks_base/blob/master/core/jni/android_net_TrafficStats.cpp)

* [[VpnService]]

* [Android-X86 on VirtualBox](http://artemave.github.io/2013/05/01/faster-android-emulator-with-android-x86-on-virtualbox/)

* [A conservative guide to Proguard](http://omgitsmgp.com/2013/09/09/a-conservative-guide-to-proguard-for-android/)

* Singing APK
```
keytool -genkey -v -keystore my-release-key.keystore -alias alias_name -keyalg RSA -keysize 2048 -validity 10000
jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore my-release-key.keystore my_application.apk alias_name
```
If the APK is already signed you need to unzip it, remove the META_INF/ directory and its contents and zip the result to a new APK before signing it.
(If the APK has not been zip-aligned, it may be necessary to use `zipalign`. Something like `zipalign -v 4 yourapk.apk  signedapk.apk`)

* Windows ADB (USB drivers not needed)
On windows go to `c://Users/{your-username}/.android`
On Linux `~/.android`

open the file `adb-usb.ini` on a text editor and add the lines from `https://raw.githubusercontent.com/apkudo/adbusbini/master/adb_usb.ini`

Save the file, open a CMD (or terminal) and type:
```
adb kill-server (enter)
adb start-server (enter)
```
reconnect the device, now it should be recognized.


* copy files from android device
```
run-as com.your.packagename cat databases/database.db > /sdcard/database.db
```

### Resources for learning

* [Android UI patterns](http://www.androiduipatterns.com/p/smashing-android-ui.html)

* [Udacity Android Course](https://classroom.udacity.com/courses/ud853/)

* [Codepath](http://guides.codepath.com/android) and [here](https://github.com/codepath/android_guides/wiki#getting-started)

* [Commonsware](https://commonsware.com/)

* [Design support library - Material design on older devices](http://android-developers.blogspot.co.il/2015/05/android-design-support-library.html)

* [Awesome Material Design](https://github.com/lightSky/Awesome-MaterialDesign)

* [Material design with the support library](https://www.bignerdranch.com/blog/becoming-material-with-android-design-support-library/)

* [Android Research Blog](https://androidresearch.wordpress.com/)

### Example apps

* [Material design login demo](http://sourcey.com/beautiful-android-login-and-signup-screens-with-material-design/)

* [Kickstarter](https://github.com/kickstarter/android-oss)

* [Google I/O 2016](https://github.com/google/iosched/blob/master/doc/IMAGES.md)

* [Pockethub - formerly github app](https://github.com/pockethub)

* [Android examples](http://androidexample.com/)

* [Weather app](https://github.com/martykan/forecastie)



* [[MIUI]]


* [[Android application development]]

* [Android app reverse engineering](https://maddiestone.github.io/AndroidAppRE/reversing_native_libs.html#exercise-5---find-the-address-of-the-native-function)

* [Frida - inject scripts into android apps](https://frida.re/docs/home/) and [frida without root](https://koz.io/using-frida-on-android-without-root/)