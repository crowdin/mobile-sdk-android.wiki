### Android TV

Android TV is a smart TV operating system based on Android and developed by Google for television sets, digital media players, set-top boxes, and soundbars.

The **Crowdin SDK is compatible with Android TV**. You can use Over-The-Air, Screenshots, Real-Time Preview features for your Android TV application in the same way as in the case of regular Android apps.

<img src="https://github.com/crowdin/mobile-sdk-android/blob/docs/screenshots/android-tv.png" width="1000" height="auto" />

### Fire OS

Fire OS is a mobile operating system based on the Android Open Source Project and created by Amazon for its Fire tablets, Echo smart speakers, and Fire TV devices.

|Fire OS Version|Android Version|
|---|---|
|Fire OS 5|Based on Android 5.1 (Lollipop, API level 22)|
|Fire OS 6|Based on Android 7.1 (Nougat, API level 25)|
|Fire OS 7|Based on Android 9 (Pie, API level 28)|

Because both Amazon Fire TV and Android TV use Android, you can push the same Android app out to both the Amazon Appstore and Google Play Store.

When testing out your Amazon Fire TV app code, you use an actual Fire TV device (either the set-top box or stick) instead of a virtual emulator. See Connect to Fire TV Through ADB for more details.

The **Crowdin SDK is compatible with Fire OS**. You can use Over-The-Air, Screenshots, and Real-Time Preview features.

**Note**: some issues are observed with the `initCrowdinControl` and overlay permission. In case you have such issues, please disable SDK Controls.