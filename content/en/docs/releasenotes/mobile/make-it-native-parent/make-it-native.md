---
title: "Make It Native App"
url: /releasenotes/mobile/make-it-native/
weight: 8
description: "These release notes showcase each release of the iOS and Android Make It Native app versions."
#ki: "Augmented Reality (AR) Feature" - MOO-1312
---

Depending on the Mendix version your app is developed in and the device you want to run on, you need a different Make It Native app. For more information on how to get the correct version, see the [Getting the Make It Native App](/refguide/mobile/getting-started-with-mobile/prerequisites/#get-min-app) section in *Native App Prerequisites and Troubleshooting*.

## Android 11.18.0 / iOS 11.18.0

**Release date: December 21, 2026**

### Improvements

* We upgraded React Native to 0.88.0. On iOS the app now uses the scene-based lifecycle (`SceneDelegate`).
* The app now uses Hermes V1 (HBC bytecode version 99). JavaScript bundles compiled with Hermes 0.16.0 (bytecode version 96) can no longer be loaded, and thus must be compiled with `hermes-compiler` 260318099.0.4.
* We upgraded `@op-engineering/op-sqlite` to 18.2.5, `react-native-gesture-handler` to 2.33.0, `react-native-reanimated` to 4.7.1, `react-native-worklets` to 0.13.0, `react-native-screens` to 4.28.0, `react-native-nitro-modules` to 0.36.2, `react-native-blob-util` to 0.24.11, `react-native-safe-area-context` to 5.8.1, and the `@react-native-vector-icons/*` family to 13.x (to match `appdev/client`, which uses `@react-native-vector-icons/common` 13.0.3).
* We removed `react-native-track-player`, since the **Play sound** action of Native Mobile Resources now uses `react-native-sound`. This also fixes a crash on Android when opening the Video Player widget, caused by `react-native-track-player` bringing in an older ExoPlayer version alongside the one used by `react-native-video`.

## Android 11.12.3 / iOS 11.12.3

**Release date: Nov 19, 2026**

### Breaking Changes / Improvements

* We updated `react-native-vision-camera` from v4.7.3 to v5.2.3 and added `react-native-vision-camera-barcode-scanner` v5.2.3 and `react-native-nitro-image` v0.15.2. We also updated `react-native-nitro-modules to v0.37.0.`react-native-vision-camera-barcode-scanner` is only used on Android; on iOS the Barcode Scanner widget uses Apple's built-in scanner from `react-native-vision-camera`.
* Because of this update, the [Barcode Scanner](https://github.com/mendix/native-widgets/tree/main/packages/pluggableWidgets/barcode-scanner-native) widget is required to be version 4.6.0 or above (Native Mobile Resources version 12.7.0 or above) for compatibility. Older versions of the widget will not work in this version or above of Make It Native.
* We updated `react-native-video` from v6.19.2 to v6.19.3.
* We removed the unused `react-native-track-player` library and its patch.

### Fixes

* We fixed the behavior of the Android back button closing the app instead of navigating back within a Mendix app.

## Android 11.12.2 / iOS 11.12.2

**Release date: September 18, 2026**

### Improvements 

* We migrated iOS to the UIKit scene delegate lifecycle.
* We migrated from the deprecated `@react-native-community/geolocation` to `react-native-nitro-geolocation`.

### Fixes

* We fixed scenarios where the Android splash screen was stretched. The Mendix logo is now centered and displayed with the correct proportions on all screen sizes.

## Android 11.12.1 / iOS 11.12.1

**Release date: August 12, 2026**

### Improvements 

* We replaced `@notifee/react-native` with the `react-native-notify-kit` library.

## Android 11.12.0 / iOS 11.12.0

**Release date: July 6, 2026**

### Improvements 

* We improved the build time on iOS for Make it Native by using prebuilt `react-native` binaries.
* On Android, `READ_MEDIA_IMAGES` and `READ_MEDIA_VIDEO` were explicitly removed following [Google Play's Photo and Video Permissions policy](https://support.google.com/googleplay/android-developer/answer/14115180).

## Android 11.11.0 / iOS 11.11.0

**Release date: June 3, 2026**

### Improvements 

* We upgraded the core stack to React Native 0.84.1 and aligned related React dependencies.
  
## Android 11.10.0 / iOS 11.10.0

**Release date: May 20, 2026**

### Fixes 

* We upgraded the core stack to React Native 0.83.4 and aligned related React dependencies.
* We fixed a CocoaPods installation issue that was caused by xcodeproj object version 70.
* We fixed an issue where version log events were not recorded in Firebase for Android.
* We fixed an issue which occurred when building apps in Xcode 26.4 and above.

## Android 11.9.0 / iOS 11.9.0

**Release date: April 10, 2026**

### Fixes 

* We fixed an issue where debug builds crashed with a `SIGABRT` error on Xcode 26 when passing data through F14 hash maps under the new architecture.

## Android 11.8.0 / iOS 11.8.0

**Release date: March 12, 2026**

### Improvements 

* We added support for Native Templates using the `flash-list` dependency.

## Android 11.7.0 / iOS 11.7.0

**Release date: February 10, 2026**

### Improvements 

* This new version is compatible with Mendix 11.7.0

## Android 11.6.7 / iOS 11.6.7

**Release date: August 12, 2026**

### Fixes

* We replaced `@notifee/react-native` with the `react-native-notify-kit` library.

## Android 11.6.6

**Release date: July 6, 2026**

### Fixes

* We addressed a Google Play Policy change related to [restricted permissions](https://support.google.com/googleplay/android-developer/answer/16935362?visit_id=639189272133535581-612682188&rd=1).

## Android 11.6.4 / iOS 11.6.4

**Release date: February 2, 2026**

### Fixes

* We fixed the OPSQLite pod to skip bundled XCFramework slices.
* We fixed an issue with checking and requesting `read-media` permissions on Android devices using SDK 33+.
* We addressed npm audit issues.
* We fixed session cookie persistence on iOS.
* We migrated to Node version 24.
* We fixed GCC preprocessor definitions.
* We fixed a file-not-found exception in Native FS.
* We updated `@react-native-community/cli` and related packages to version 18.0.1.
* We upgraded `react-native` to version 0.78.2.
* We updated `react-native-gesture-handler` to version 2.25.0.
* We updated `react-native-safe-area-context` to version 5.4.1.
* We updated `react-native-screens` to version 4.9.1.

### Improvements

* We enhanced the edge-to-edge viewing experience on Android.
* We upgraded to Swift version 5 for iOS builds.
* We updated OPSQLite to a new minor version, which includes 16 KB page alignment for vector search lib 7 and an updated Gradle configuration. We also updated the build YAML and patch file for this OPSQLite version.
* We removed the old Mendix native configuration.

## Android 11.5.0 / iOS 11.5.0

**Release date: November 25, 2025**

### Fixes

* We updated the native binary version to 31 to match Studio Pro 11.5.
* We removed unused configurations from the Xcode project settings.
* We fixed an issue where TextInput-based fields like the text box and text area would not receive focus on Android devices via touch.

### Improvements

* We updated the pod install script in `package.json` to use bundle.
* We added support for the new React Native architecture.
* We changed the Mendix native dependency source from source code to a tarball.

## Android 11.4.1 / iOS 11.4.1

**Release date: November 11, 2025**

* We updated the version of @mendix/native to 10.3.1 to update op-sqlite version to 15.0.7.

## Android 11.4.0 / iOS 11.4.0

**Release date: November 5, 2025**

* We updated the version of @mendix/native to 10.3.0 to fix the `components.json` errors.
* We updated Firebase packages to newer versions.

## Android 11.3.1 / iOS 11.3.1

**Release date: October 8, 2025**

* We migrated from `react-native-camera` to `react-native-vision-camera` for new architecture compatibility.

## Android 11.3.0 / iOS 11.3.0

**Release date: October 3, 2025**

* We updated the outdated dependencies for new architecture compatibility.

## Android 11.1.0 / iOS 11.1.0

**Release date: July 31, 2025**

* We renamed the app to "Make It Native" and aligned its versioning with Studio Pro, so each Studio Pro version (for example, 11.1.x) now uses the matching Make It Native version (for example, 11.1.x).

## Android 10.24.9 / iOS 10.24.9

**Release date: March 11, 2026**

* We rotated the Google Maps API keys.

## Android 10.24.8 / iOS 10.24.8

**Release date: February 23, 2026**

* We fixed an issue with the `@react-native-community/geolocation` package.

## Android 10.24.7 / iOS 10.24.7

**Release date: January 30, 2026**

* We fixed an issue with checking and requesting `read-media` permissions on Android devices using SDK 33+.

## Android 10.24.6 / iOS 10.24.6

**Release date: January 13, 2026**

### Fixes

* We fixed the iOS session cookie persistence issue.
* We fixed GCC preprocessor definitions.
* We updated `react-native-vision-camera` to v4.7.3, which includes an upstream fix for an Android crash occurring during camera module initialization.
* We removed augmented reality support.

### Improvements

* We improved the UI for users who use three-button navigation when edge-to-edge mode is enabled.

## Android 10.24.4 / iOS 10.24.4

**Release date: November 25, 2025**

* We migrated to `react-native-vision-camera` to fix barcode scanner issues on Android.

## Android 10.24.3

**Release date: November 14, 2025**

* We fixed an issue where text inputs would not receive focus on Android when running apps through Make it Native 10 on physical devices.

## Android 10.24.1

**Release date: October 29, 2025**

* We added support for 16KB page size alignment.

## Android 10.24.0 / iOS 10.24.0

**Release date: July 31, 2025**

* We renamed the app to "Make It Native" and aligned its versioning with Studio Pro, so each Studio Pro version (for example, 10.24.x) now uses the matching Make It Native version (for example, 10.24.x).

## Android 5.0.2 / iOS 5.0.2

**Release date: July 2, 2025**

### Improvements

* We made this new version is compatible with Mendix 10.24.

## Android 5.0.1 / iOS 5.0.1

**Release date: May 30, 2025**

### Improvements

* This new version is compatible with Mendix 10.22.

## Android 4.2.0 / iOS 4.2.0

**Release date: March 28, 2025**

### Improvements

* This new version is compatible with Mendix 10.21.

## Android 4.1.0 / iOS 4.1.0

**Release date: February 26, 2025**

### Improvements

* This new version is compatible with Mendix 10.20.

## Android 4.0.1

**Release date: February 25, 2025**

### Fixes

* We fixed issues causing crashes when reloading the native app.

## Android 4.0.0 / iOS 4.0.0

**Release date: January 30, 2025**

### Fixes

* We fixed an issue with the bundle identifier in the **Dev** scheme on Xcode.

### Improvements

* We have changed our offline database management backend (ODMB) to OP-SQLite. Native apps need to be rebuilt via Studio Pro (**App** > **Build Native Mobile App**).

## iOS 3.2.1

**Release date: Jun 3, 2025**

### Fixes

* We fixed an issue that caused apps to crash when using the React client in Mendix Studio Pro version 10.21.

## Android 3.2.1 / iOS 3.2.0

**Release date: May 21, 2025**

### Improvements

* The latest version of Studio Pro 10.18 includes bug fixes and performance improvements.

## Android 3.1.8 / iOS 3.1.8

**Release date: March 31, 2025**

### Fixes

* We applied fixes to Sample Apps.

## Android 3.1.7 / iOS 3.1.7

**Release date: March 29, 2025**

### Improvements

* We enabled the **Sample Apps** section.

## Android 3.1.6 / iOS 3.1.6

**Release date: March 26, 2025**

### Fixes

* We updated @react-native-community/geolocation to version 3.4.0 to resolve location-related issues.

## Android 3.1.2 / iOS 3.1.2

**Release date: February 3, 2025**

### Improvements

* The new version of MiN is compatible with Studio Pro 10.18.

### Important Notes

* We disabled JavaScriptCore(JSC) entirely and now only support Hermes.
* Apps created in Studio Pro 10.18 and above will automatically use Hermes without any additional configuration.

## Android 3.0.0 / iOS 3.0.0

**Release date: July 31, 2023**

### Improvements

* We upgraded our React Native version to 0.73.9. This significant update improves performance and increases compatibility with React Native's latest features.

## Android 2.0.1

**Release date: April 4, 2024**

### Fixes

* We fixed a bug which caused an incorrect interpretation of the link generated by the QR code.

## iOS 2.0.0 / Android 2.0.0{#upgraded-react-min}

**Release date: December 21, 2023**

### Improvements

* We upgraded our React Native to 0.72.7. This significant update improves performance and increases compatibility with React Native's latest features.

### Compatibility Notice

* **Compatible with 10.6 to 10.10** – This version of the MIN app is designed to work exclusively with **Mendix Studio Pro 10.6 to 10.10**. Users on Mendix Studio Pro versions below 10.6 should continue to use Make It Native 9 for app development and testing purposes. See [Getting the Make It Native App](/refguide/mobile/getting-started-with-mobile/prerequisites/#get-min-app) for a precise list of which MIN versions work with Studio Pro versions.
* **Critical Update** – With the upgrade to React Native 0.72.7, it is essential for all users to update their app to this latest version. Please note that older versions of the MIN app will no longer function after this update. We strongly advise all users to install this update immediately to continue using the app without interruption.

### Known Issues {#known-issues-200}

* **Augmented Reality (AR) Feature** - We are currently aware of an issue where the AR functionality is not operating as expected in the MIN app. We are actively working on a solution and we aim to fix this issue in a subsequent update.

## iOS 1.2.1 / Android 1.2.1

**Release date: November 24, 2023**

### Features

* We added new apps to Showcase:
    * Citrus Grove Retail: a grocery store online shopping app
    * New Garden County Inspection: an inspection and task assignment app

## iOS 1.2.0 / Android 1.2.0

**Release date: October 16, 2023**

### Fixes

* We fixed an issue related to Firebase integration. This fix ensures improved stability and a smoother experience while using the Make It Native app.

## iOS 1.1.0 / Android 1.1.0

**Release date: September 15th, 2023**

### New Features

* We added a new history integration feature for Android. Now you can easily see your most recent successful network connections.

### Improvements

* We introduced fresh visual designs for Make It Native 10.

### Fixes

* We upgraded `react-native-device-info` to version 8.7.1 to enhance device compatibility and performance.
* We updated the Showcase Banking App.

## iOS 1.0.3

**iOS Release date: July 22nd, 2023**

### Improvements

* We made the **Launch App** screen consistently remember your previously used URL.
* The **History** tab now automatically opens the launch screen to quickly launch your app.

### Fixes

* We fixed the **History** tab so it no longer saves duplicate entries.
* We fixed rendering the onboarding screens on all devices.
* We fixed several design and usability issues throughout the app.

## Android 1.0.0

**Android Release date: July 7th, 2023**

This is the official release of the Android version of the Make It Native 10 app, with support for Mendix Studio Pro 10.0.

Both Android and iOS versions allow you to preview and debug your locally running native app on any supported mobile platform.

### Improvements

* We made the default language `- en-US`.
* We refreshed the app's design with a cleaner and more intuitive layout.
* We improved visual elements and icons for a more polished and modern look.

## iOS 1.0.0

**iOS Release date: June 27th, 2023**

This is the official release of the iOS version of the Make It Native 10 app, with support for Mendix Studio Pro 10.0.

Both Android and iOS versions allow you to preview and debug your locally running native app on any supported mobile platform.

### New Features

* We introduced the **History** tab, allowing you to access frequently visited URLs without retyping them.
