# Missing parts: HappyMod

Stopped by: native code (SecShell) that the Linux test run can't load. Fixable: yes on iPhone where the native-code translation covers that library.

com.happymod.apk 3.4.5 · converted 2026-12-30 13:19 UTC · [run](https://github.com/s67ybgzrd9-dot/apk-to-ipa-lab/actions/runs/52758185362)

**0 Android parts called but not translated; 6 errors caught; 7 native libraries; 99.8% of Android uses covered**

These are the parts of the app the translator could not turn into working iPhone code. To get them covered, copy the block at the end and send it to Claude.

## Errors the runtime caught

- Application.attachBaseContext: java.lang.UnsatisfiedLinkError: no SecShell in java.library.path: /usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib (3x)
- start com.happymod.apk.hmmvp.main.LaunchActivity: java.lang.RuntimeException: can't create activity com.happymod.apk.hmmvp.main.LaunchActivity (3x)

## In the app's code but not reached on the test run

These are stand-ins too; they matter when a screen the test didn't open uses them.

- `android.app.AppComponentFactory.instantiateActivity()` from com.SecShell.SecShell.AP.instantiateActivity
- `android.app.AppComponentFactory.instantiateApplication()` from com.SecShell.SecShell.AP.instantiateApplication
- `android.app.AppComponentFactory.instantiateClassLoader()` from com.SecShell.SecShell.AP.instantiateClassLoader
- `android.app.AppComponentFactory.instantiateProvider()` from com.SecShell.SecShell.AP.instantiateProvider
- `android.app.AppComponentFactory.instantiateReceiver()` from com.SecShell.SecShell.AP.instantiateReceiver
- `android.app.AppComponentFactory.instantiateService()` from com.SecShell.SecShell.AP.instantiateService
- `dalvik.system.DexFile.getName()` from com.SecShell.SecShell.a.a
- `dalvik.system.DexFile.loadDex()` from com.SecShell.SecShell.a$c.b

## Android classes the runtime lacks

- android.app.AppComponentFactory (13)
- dalvik.system.DexFile (2)

## Native libraries

- `libCSTAMP.so`
- `libHappymodPrincess.so`
- `libSecShell-x86.so`
- `libSecShell.so`
- `libglide-webp.so`
- `libimage_processing_util_jni.so`
- `libjlibtorrent-1.2.15.2.so`

## Send this back

Copy everything in the box and send it to Claude to get these parts into the translator.

```text
APK2IPA missing-parts feedback v1
app: HappyMod | package com.happymod.apk | version 3.4.5 | sdk 21-33
converter: eb1626cbfd | 2026-12-30 13:19 UTC | https://github.com/s67ybgzrd9-dot/apk-to-ipa-lab/actions/runs/52758185362
summary: 0 Android parts called but not translated; 6 errors caught; 7 native libraries; 99.8% of Android uses covered
verdict: Stopped by: native code (SecShell) that the Linux test run can't load. Fixable: yes on iPhone where the native-code translation covers that library.
errors:
  Application.attachBaseContext: java.lang.UnsatisfiedLinkError: no SecShell in java.library.path: /usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib x3
  start com.happymod.apk.hmmvp.main.LaunchActivity: java.lang.RuntimeException: can't create activity com.happymod.apk.hmmvp.main.LaunchActivity x3
reached-not-called:
  android.app.AppComponentFactory.instantiateActivity()
  android.app.AppComponentFactory.instantiateApplication()
  android.app.AppComponentFactory.instantiateClassLoader()
  android.app.AppComponentFactory.instantiateProvider()
  android.app.AppComponentFactory.instantiateReceiver()
  android.app.AppComponentFactory.instantiateService()
  dalvik.system.DexFile.getName()
  dalvik.system.DexFile.loadDex()
missing-classes:
  android.app.AppComponentFactory (13)
  dalvik.system.DexFile (2)
native:
  libCSTAMP.so
  libHappymodPrincess.so
  libSecShell-x86.so
  libSecShell.so
  libglide-webp.so
  libimage_processing_util_jni.so
  libjlibtorrent-1.2.15.2.so
end
```
