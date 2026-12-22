---
title: "Native Template 19"
url: /releasenotes/mobile/nt-19-rn/
weight: 80
description: "Native Template 19"
---

## 19.1.10

**Release date: Dec 17, 2026**

### Fixes

- We fixed an issue on Android where the splash screen was stretched. The splash image now keeps its aspect ratio and center position on all screen sizes.
- We fixed an issue on iOS where text inputs were not moved above the on-screen keyboard, so the keyboard could cover the input being edited.
- We fixed an issue on Android where building the app module directly (for example `./gradlew :app:assembleAppstoreRelease`) failed at the CMake configure step for most native libraries. We removed `org.gradle.configureondemand=true` from `android/gradle.properties`.

## 19.1.9

**Release date: Nov 23, 2026**

### Improvements

* We updated `react-native-video` from v6.19.2 to v6.19.3.

### Fixes

* We excluded `react-native-vision-camera-barcode-scanner` from iOS. The Barcode Scanner widget only uses it on Android; on iOS it uses Apple's built-in scanner from `react-native-vision-camera`.
* We removed the unused `react-native-track-player` library and its patch.
* We pinned the Hermes compiler (`hermes-compiler`) to 0.15.1 so it matches the Hermes V0 engine. Previously the Android build compiled the Developer App bundle with the Hermes V1 compiler, causing a `"Wrong bytecode version. Expected 96 but got 98"` error on launch.

### Breaking Changes

* This version of Native Template is required for the Barcode Scanner widget version 4.6.0 or above (Native Mobile Resources version 12.7.0 or above).

## 19.1.8

**Release date: Oct 28, 2026**

### Fixes

* We fixed an issue on Android where the **Clear data** checkbox on the **Developer App** starting page was hidden behind the bottom navigation bar due to edge-to-edge display.

## 19.1.7

**Release date: Sep 23, 2026**

### Fixes

* We removed unused Android permissions coming in from manifest mergers.

## 19.1.6

**Release date: Sep 16, 2026**

### Improvements

* We migrated iOS to the UIKit scene delegate lifecycle.

## 19.1.5

**Release date: Sep 1, 2026**

### Fixes

* We addressed a random scenario where Gradle would resolve to using the Hermes v1 compiler instead of the old Hermes override in `gradle.properties`. This threw issues with `"...bytecode mismatch..."`.

## 19.1.4

**Release date: Aug 24, 2026**

### Improvements

* We hardened the Android main screen against overlay and tapjacking attacks, and removed the unused `SYSTEM_ALERT_WINDOW` permission.

## 19.1.3

**Release date: Aug 7, 2026**

### Fixes

* We fixed an issue that could cause iOS apps to restart repeatedly after an OTA update.
* We replaced `@notifee/react-native` with the `react-native-notify-kit` library.
* We addressed an issue on iOS where a iOS-system dialog would open during app startup and request a password. This was identified as part of Keychain read queries when a one-time keychain migration occurred.

## 19.1.1

**Release date: Jul 3, 2026**

### Fixes

* We fixed an issue that could cause iOS apps to restart repeatedly after an OTA update.

## 19.0.5

**Release date: May 12, 2026**

### Fixes

* We fixed the CocoaPods installation issue that was caused by `xcodeproj object version` 70.

## 19.0.4

**Release date: May 4, 2026**

### Improvements

* We updated vulnerable `okhttp`, `jackson`, and `security-crypto` dependencies.

## 19.0.3

**Release date: April 29, 2026**

### Fixes

* We fixed an issue where version logs events were not recorded in Firebase for Android.
* We fixed an issue which occurred when building apps in Xcode 26.4 and above.

## 19.0.2 {#1902}

**Release date: April 22, 2026**

### Improvements

* We updated `mendix-native` to v0.4.1, strengthening Android cookie encryption by migrating from `AES/CBC/PKCS7Padding` to `AES/GCM/NoPadding`.

## 19.0.1 {#1901}

**Release date: April 22, 2026**

### Fixes

* We fixed an iOS build issue introduced by the React Native `0.83.4` upgrade by removing the incorrect `override` keyword from AppDelegate application lifecycle methods.

## 19.0.0 {#1900}

**Release date: April 20, 2026**

### Improvements

* We upgraded the core stack to React Native `0.83.4` and aligned related React dependencies.
* We upgraded multiple React Native ecosystem dependencies for compatibility and stability, including CLI, navigation, animation, media, and platform modules.
* We migrated from `react-native-vector-icons` to the scoped `@react-native-vector-icons/*` package set.
* We updated `.gitignore` to more precisely exclude `node_modules` directories in specific locations.
* We added `@shopify/flash-list` to support the migration from FlatList to FlashList.
* We upgraded `react-native-tab-view` from `3.5.2` to `4.3.0`.

### Fixes

* We fixed iOS builds crashing when built with Xcode 26.
