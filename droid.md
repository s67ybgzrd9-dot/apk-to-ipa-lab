# Android-lite: HappyMod

android.jar: /usr/local/lib/android/sdk/platforms/android-38.0-beta1/android.jar
assets: 11 files in the APK, 0 under names that start with a dot
own APK kept for native code: 4.0M
dex2jar: patched NewTransformer.java into dex-ir-2.4.39.jar
dex2jar: 1 dex files -> 542 classes
ctorfix: 172 shared return tails copied onto their paths in 72 methods
ctorfix: 0 methods with mixed-up value kinds repaired, 0 with too small a max stack, 55 new arrays given a slot of their own
ctorfix: 0 constructors put back in 0 classes
java library: 33 newer members added to dalvik/system/VMRuntime, java/net/NetworkInterface, java/util/Locale, libcore/io/BlockGuardOs, sun/misc/Unsafe
MobiVM boxing fix: ios/arm64/librobovm-core.a: 6 instructions changed (numbers near Integer.MAX_VALUE box without a crash)
MobiVM boxing fix: ios/arm64-simulator/librobovm-core.a: 6 instructions changed (numbers near Integer.MAX_VALUE box without a crash)
MobiVM boxing fix: ios/x86_64-simulator/librobovm-core.a: 2 instructions changed
MobiVM argument fix: ios/arm64/librobovm-core.a: 30 instructions changed (booleans, bytes, chars and shorts take their own size on the stack)
MobiVM argument fix: ios/arm64-simulator/librobovm-core.a: 30 instructions changed (booleans, bytes, chars and shorts take their own size on the stack)
app classes: 542 (dropped 0 that the runtime provides)
native methods given Java bodies: 0; library loads routed: 1; native methods with no stand-in: 19
compat: 1 missing methods rewritten, 0 without helper, 0 classes absent from the rt
java resources: 146 files from the APK added to app.jar
coverage: 99.8% (8136 of 8151 framework uses), 2 missing classes, 0 missing members
## Not covered yet: Android classes in the app's code (uses; some may sit on paths it never takes)
- android.app.AppComponentFactory (13)
- dalvik.system.DexFile (2)

## Missing methods and fields in classes the runtime has (uses)

## Missing uses by package
- android.app: 13
- dalvik.system: 2
verify: 0 of 6473 app methods have code the JVM cannot map
lx: assembling on Linux failed (the Mac tries again):                       ~~~~~~~~^^^^^^^^^^^^^^ KeyError: 5 
autostub: 2 classes generated (2 overrides inherited from the runtime), 0 members added, 0 filled in
JDK classes used at run time that the iPhone runtime lacks: 0

## Linux test run (headless Android-lite)
exit 0
SUMMARY: FAIL (app errors logged)

## Steps
- `wait 3000` -> ok
- `shot 01-launch` -> saved 01-launch.png
- `dump 01-launch` -> saved 01-launch.tree.txt
- `wait 3000` -> ok
- `shot 02-later` -> saved 02-later.png

## Missing Android features hit

## App errors (first line of each)
- droid-crash: Application.attachBaseContext: java.lang.UnsatisfiedLinkError: no SecShell in java.library.path: /usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib
- droid-crash: start com.happymod.apk.hmmvp.main.LaunchActivity: java.lang.RuntimeException: can't create activity com.happymod.apk.hmmvp.main.LaunchActivity

## Smoothness
- idle layouts: 0 in 1 s (0 views measured)
- idle main thread: longest task 0 ms, 0 over 16 ms
- full relayout: 0.0 ms, 2 views measured
- one-view relayout: 0.01 ms, 2 views measured

## Notes (system actions)

## Log (last 200 lines)
```
droid: start com.happymod.apk density 3.0 screen 1170x2289
droid-crash: Application.attachBaseContext: java.lang.UnsatisfiedLinkError: no SecShell in java.library.path: /usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib
	at java.base/java.lang.ClassLoader.loadLibrary(ClassLoader.java:2434)
	at java.base/java.lang.Runtime.loadLibrary0(Runtime.java:818)
	at java.base/java.lang.System.loadLibrary(System.java:2006)
	at lab.natives.Natives.loadLibrary(Natives.java:33)
	at com.SecShell.SecShell.AW.attachBaseContext(Unknown Source)
	at android.app.Application.lab$attach(Application.java:38)
	at lab.droid.Droid$5.run(Droid.java:210)
	at lab.droid.Droid.guard(Droid.java:513)
	at lab.droid.Droid.boot(Droid.java:210)
	at lab.droid.Droid.start(Droid.java:58)
	at lab.droid.headless.Main.main(Main.java:70)

droid: provider com.google.firebase.provider.FirebaseInitProvider not created: java.lang.NoClassDefFoundError: x2/p
droid: provider androidx.core.content.FileProvider not created: java.lang.ClassNotFoundException: androidx.core.content.FileProvider
droid: provider com.luck.picture.lib.basic.PictureFileProvider not created: java.lang.ClassNotFoundException: com.luck.picture.lib.basic.PictureFileProvider
droid: provider androidx.startup.InitializationProvider not created: java.lang.ClassNotFoundException: androidx.startup.InitializationProvider
droid-gms: Play services stand-in ready (location, push, sign-in, billing on Apple's services)
droid-crash: start com.happymod.apk.hmmvp.main.LaunchActivity: java.lang.RuntimeException: can't create activity com.happymod.apk.hmmvp.main.LaunchActivity
	at lab.droid.Droid$13.run(Droid.java:341)
	at lab.droid.Droid.guard(Droid.java:513)
	at lab.droid.Droid.create(Droid.java:337)
	at lab.droid.Droid$12.run(Droid.java:295)
	at lab.droid.headless.HeadlessBackend.run0(HeadlessBackend.java:140)
	at lab.droid.headless.HeadlessBackend.run(HeadlessBackend.java:127)
	at lab.droid.headless.Main.main(Main.java:70)
Caused by: java.lang.ClassNotFoundException: com.happymod.apk.hmmvp.main.LaunchActivity
	at java.base/jdk.internal.loader.BuiltinClassLoader.loadClass(BuiltinClassLoader.java:641)
	at java.base/jdk.internal.loader.ClassLoaders$AppClassLoader.loadClass(ClassLoaders.java:188)
	at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:525)
	at java.base/java.lang.Class.forName0(Native Method)
	at java.base/java.lang.Class.forName(Class.java:377)
	at lab.droid.Droid$13.run(Droid.java:340)
	... 6 more

## Not covered yet: Android parts the app called while running (calls)
- none: everything it called on the test run is covered

## Errors the runtime caught (the app kept going)
- start com.happymod.apk.hmmvp.main.LaunchActivity: java.lang.RuntimeException: can't create activity com.happymod.apk.hmmvp.main.LaunchActivity (3)
- Application.attachBaseContext: java.lang.UnsatisfiedLinkError: no SecShell in java.library.path: /usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib (3)
missing parts: 0 Android parts called but not translated; 6 errors caught; 7 native libraries; 99.8% of Android uses covered
