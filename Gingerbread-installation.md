I successfully tried to install BlankStore.apk on Android 2.3.7 phone (Samsung GT-i5700).

What did I do:
* Followed [this guide](https://o9i.de/2015/10/23/howto-gmscore.html)
* * at step 2.
* * * installed the [GB version](http://forum.xda-developers.com/xposed/xposed-ported-to-gingerbread-update-to-t2739034) of Xposed
* * at step 3.
* * * built **microG Services Core** from this repo - [helpful link](https://github.com/microg/android_packages_apps_GmsCore/wiki/Building)
* * * built **FakeGapps**  from [that repo](https://github.com/lajonss/FakeGApps), using same building and signing instructions

What did I check:
* updating an app through BlankStore (called Ftp Server)
* running an app that (I think) requires google services (called Jakdojade)