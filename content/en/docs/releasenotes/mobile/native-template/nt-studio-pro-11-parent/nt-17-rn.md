---
title: "Native Template 17"
url: /releasenotes/mobile/nt-17-rn/
weight: 90
description: "Native Template 17"
---

## 17.4.4

**Release date: Dec 17, 2026**

### Fixes

- We fixed an issue on Android where the splash screen was stretched. The splash image now keeps its aspect ratio and center position on all screen sizes.
- We fixed an issue on iOS where text inputs were not moved above the on-screen keyboard, so the keyboard could cover the input being edited.
- We fixed an issue on Android where building the app module directly (for example `./gradlew :app:assembleAppstoreRelease`) failed at the CMake configure step for most native libraries. We removed `org.gradle.configureondemand=true` from `android/gradle.properties`.

## 17.4.3

**Release date: Dec 9, 2026**

## Fixes

- We fixed an issue on iOS where a deep link that cold started the app was not delivered to React Native, causing `Linking.getInitialURL()` to return `null`.

## 17.4.2

**Release date: Aug 24, 2026**

### Improvements

* We hardened the Android main screen against overlay and tapjacking attacks, and removed the unused `SYSTEM_ALERT_WINDOW` permission.

## 17.4.1

**Release date: Aug 7, 2026**

### Improvememnts

* We upgraded Android SDK version to 36.
* We replaced `@notifee/react-native` with the `react-native-notify-kit` library.

### Fixes

* We fixed an issue that could cause apps to restart repeatedly after an OTA update on iOS.

## 17.4.0 {#1740}

**Release date: June 23, 2026**

### Fixes

* We fixed an issue that caused iOS apps to restart repeatedly after an OTA update.

## 17.3.0 {#1730}

**Release date: June 3, 2026**

### Fixes

* We fixed an issue that caused Android apps to restart repeatedly after an OTA update.

## 17.2.1 {#1721}

**Release date: May 12, 2026**

### Fixes

* We fixed the CocoaPods installation issue that was caused by `xcodeproj object version` 70.

## 17.2.0 {#1720}

**Release date: April 29, 2026**

### Fixes

* We fixed an issue where version logs events were not recorded in Firebase for Android.
* We fixed an issue which occurred when building apps in Xcode 26.4 and above.

## 17.1.0 {#1710}

**Release date: April 8, 2026**

### Fixes

* We added a new dependency for `@shopify/flash-list` to support the migration from FlatList to FlashList.
* We fixed iOS builds crashing when building with Xcode 26 due to Folly.

## 17.0.4 {#1704}

**Release date: January 22, 2026**

### Improvements

* We added the `LocationWhenInUse` permission to the iOS configuration to support `react-native-permissions`.

## 17.0.3 {#1703}

**Release date: January 15, 2026**

### Improvements

* We removed leftover Detox references from the Android build files. This fixes an issue where generating Android APKs would fail due to Detox dependencies not being found.

## 17.0.2 {#1702}

**Release date: January 12, 2026**

### Improvements

* We updated `mendix-native` to v0.3.1, enabling session cookie persistence and restoration on iOS.

## 17.0.1 {#1701}

**Release date: December 24, 2025**

### Improvements

* We changed `NSAppTransportSecurity` in **production** versions of projects to false. For **dev** testing, we added **Info-dev.plist**.

## 17.0.0 {#1700}

**Release date: December 22, 2025**

### Improvements

* We updated the native-template for compatibility with React v19 and React Native v0.78. This brings performance, stability improvements, and new features.
* We updated the version of mendix-native to v0.3.0 to fix iOS native file system issue.
* We improved the styling when edge-to-edge mode is enabled.
