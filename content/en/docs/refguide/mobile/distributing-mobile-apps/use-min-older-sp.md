---
title: "Use MIN With Older Studio Pro Versions"
url: /refguide/mobile/distributing-mobile-apps/use-min-older-sp/
weight: 45
description: "How to build your own Make It Native app for older Studio Pro versions (such as non-LTS versions)."
---

## Introduction

The Make It Native (MIN) app lets you test native apps during development. To assess which version of MIN you should use based on your Studio Pro version, see [Getting the Make It Native App](/refguide/mobile/getting-started-with-mobile/prerequisites/#get-min-app). If a compatible version is not available for your use case, you can build the open-source app yourself.

If you need to test app-specific native dependencies, you can also [create a custom developer app](/refguide/mobile/distributing-mobile-apps/building-native-apps/how-to-devapps/).

{{% alert color="warning" %}}
Mendix does not support self-built Make It Native apps for older Studio Pro versions. If you use one, you are responsible for building and maintaining it.
{{% /alert %}}

This page is kept for reference. For current build instructions and future updates, use the following *README* files for your Studio Pro release line in the open-source Make It Native repository:

* [Studio Pro 10.24 LTS](https://github.com/mendix/make-it-native/blob/mx/10.24/README.md)
* [Studio Pro 11.12 LTS](https://github.com/mendix/make-it-native/blob/mx/11.12/README.md)
* [Studio Pro 11.17 and later (`main`)](https://github.com/mendix/make-it-native/blob/main/README.md)

For another release line, look for a matching branch in the [Make It Native repository](https://github.com/mendix/make-it-native/branches/all).

### Getting Started

Clone the Make It Native repository:

```bash
git clone https://github.com/mendix/make-it-native.git
cd make-it-native
```

#### Select Mendix Version

Check out the branch for your Studio Pro version. For example, for the Studio Pro 10.24 release line, run the following command:

```bash
git checkout mx/10.24
```

Check the [Make It Native repository branches](https://github.com/mendix/make-it-native/branches/all) to see which versions are available. Project settings and build tools can vary by branch.

#### Install Dependencies

Install a version of [Node.js](https://nodejs.org/en) compatible with the branch you checked out. To build for iOS, use a Mac with a compatible version of [Xcode](https://developer.apple.com/xcode/resources/) and install [CocoaPods](https://guides.cocoapods.org/using/getting-started.html).

From the repository root, install the app dependencies:

1. Install dependencies:

    ```bash
    npm install
    ```

1. Install pods (only for iOS):

    ```bash
    cd ios && pod install && cd ..
    ```

### Additional Setup Requirements

To build and run the native mobile app successfully, you must complete several setup steps related to external services like Firebase and Google Maps. Follow the instructions below carefully.

#### Setting up Firebase

1. Create a Firebase Project:
   1. Go to the [Firebase Console](https://console.firebase.google.com/) and create a new project.
1. Add your App to the Firebase Project:
   1. For Android, register an Android app with the package name you use for your build.
   1. For iOS, register an iOS app with the bundle identifier you use for your build.
1. Download configuration files:
   1. For Android, download the *google-services.json* file.
   1. For iOS, download the *GoogleService-Info.plist* file.
1. Place Configuration Files in Your Project:
   1. For Android, move the *google-services.json* file to the **android/app** directory.
   1. For iOS, move the *GoogleService-Info.plist* file to the **ios/DeveloperApp** directory.

#### Setting up Google Maps API

##### Getting a Google Maps API key

Follow Google's instructions to get an API key for the [Maps SDK for Android](https://developers.google.com/maps/documentation/android-sdk/get-api-key) or the [Maps SDK for iOS](https://developers.google.com/maps/documentation/ios-sdk/get-api-key).

##### Integrate the API Key into an Android Project

Open your *android/app/src/main/AndroidManifest.xml* file and find the section with the placeholder `{{GEO_API_KEY}}`. Replace `{{GEO_API_KEY}}` with your actual Google Maps API key:

```xml
<meta-data android:name="com.google.android.geo.API_KEY"
         android:value="YOUR_API_KEY_HERE"/>
```

##### Integrate the API Key into an iOS Project {#integrate-the-api-key-into-an-ios-project}

For manual Xcode builds, set `GOOGLE_MAPS_API_KEY` in `ios/DeveloperApp/Config/ApiKeys.xcconfig`. If the Fastlane lane you use reads `GOOGLE_MAPS_API_KEY` from the environment, set it before running that lane.

## Building

After installing dependencies and completing the setup, build the app for [iOS](#build-ios) or [Android](#build-android).

### iOS {#build-ios}

Build manually in Xcode, or configure Fastlane if you need to automate your builds.

#### Build Manually with Xcode {#build-ios-manually}

You do not need Fastlane to build or sign the app in Xcode. The following steps use the `mx/10.24` branch as an example:

1. Open `ios/DeveloperApp.xcworkspace` in Xcode, not the `.xcodeproj` file.
1. In `ios/DeveloperApp/Config/DeveloperApp.xcconfig`, set `BUNDLE_IDENTIFIER` to your own bundle identifier. Use the same identifier you registered with Firebase.
1. In the **DeveloperApp** target, open **Signing & Capabilities**. For a device build, select your Apple Developer team and configure signing. If you use automatic signing, select **Automatically manage signing**.
1. Select the **DeveloperApp** scheme and an iOS simulator or connected device, then choose **Product** > **Run**.

To distribute the app, select a device build destination and choose **Product** > **Archive**. In the Xcode Organizer, select the archive and choose **Distribute App** to export a signed `.ipa` or upload the build to App Store Connect for TestFlight or the App Store. Before uploading, check [Apple's current submission requirements](https://developer.apple.com/app-store/submitting/). An older branch may build locally with a toolchain that Apple no longer accepts for uploads. For details, see [Distributing your app for beta testing and releases](https://developer.apple.com/documentation/xcode/distributing-your-app-for-beta-testing-and-releases).

#### Build with Fastlane

The repository's Fastlane configuration is set up for Mendix builds. Before using it for your app, adapt it to your project:

1. Follow the [Fastlane setup instructions for iOS](https://docs.fastlane.tools/getting-started/ios/setup/) to install Fastlane.
1. Review `ios/fastlane/Fastfile` and the other configuration files in `ios/fastlane` on your branch. Set your app's bundle identifier, signing team, certificates, and provisioning profiles. If the lane uses Fastlane Match, configure it to use your own signing assets. For uploads, configure [authentication with App Store Connect](https://docs.fastlane.tools/getting-started/ios/authentication/) and provide any environment variables the lane requires.
1. From `ios`, run the lane you configured. For example, on `mx/10.24`, `fastlane internal` builds for internal testing and `fastlane beta` uploads a build to TestFlight. The `beta` lane uses `APPLE_STORE_VERSION` in `Fastfile` for the app version. If you installed Fastlane with Bundler, run the command with `bundle exec`.

Uploading to TestFlight does not release the app on the App Store. To release it, select the uploaded build and submit it for review in App Store Connect.

### Android {#build-android}

Android builds are made via Android Studio:

1. Open the repository's `android` directory in Android Studio.
1. Open `android/app/build.gradle` and change the `versionName` to the new version and `versionCode` to an integer value higher than the last release build.
1. Choose **Build** > **Generate Signed Bundle / APK**, select **APK**, and configure signing. For details, see [Sign your app](https://developer.android.com/studio/publish/app-signing#sign_release).
1. Select your branch's release build variant. For example, on `mx/10.24`, select `productionRelease`.
1. Build your Android app.

## Set Up your Developer Environment

### iOS

For local development, follow [Build Manually with Xcode](#build-ios-manually).

#### When to Reinstall Dependencies

After switching branches, reinstall the npm dependencies and pods. If the app behaves unexpectedly, reinstalling the dependencies can also help.

### Android

Set up your developer environment for Android as follows:

1. Install a recent Android Studio version.
1. Open the repository's `android` directory as an existing project or import it as a Gradle project.
1. [Update or install a recent SDK](https://developer.android.com/studio/intro/update#sdk-manager).
1. [Install a recent NDK](https://developer.android.com/studio/projects/install-ndk).
1. Select your branch's debug variant in Android Studio. For example, on `mx/10.24`, select `productionDebug`.
1. Start a Gradle sync.
1. If successful, the green play button should be usable.

#### Remote Debugging

To enable remote debugging, do the following:

1. Fill in host with *<your_ip>:8080* (you can use *localhost:8080* if you are running in an emulator or simulator).
1. Select **Enable dev mode checkbox/switch**.
1. When the app loads, open the app menu:
   * If you are running on a physical device: use a 3-tap long press or shake your device.
   * If you are running on an iOS emulator: press <kbd>Ctrl</kbd> + <kbd>Command</kbd> + <kbd>Z</kbd>.
   * If you are running on an Android emulator on Mac: press <kbd>Command</kbd> + <kbd>M</kbd>.
1. Select **Enable remote debugging** from the menu.
1. After the Chrome screen pops up, change its URL to *localhost:8083/debugger-ui/*.

#### Build from Source

Building from source is required to be able to debug React Native specific code.

Building from source can be done as follows:

1. Check out the React Native repo `https://github.com/facebook/react-native.git`.
1. Paste the **Package** folder into the developer app's **node_modules/react-native** folder.
1. Toggle `BUILD_RN_FROM_SOURCE=true` in `gradle.properties`.
1. Clean and build app.

#### Remote Debugging on an Android Emulator

You cannot use `localhost`, as it points to the Android simulator instead of the host machine.
To work around this, do one of the following:

* Use `10.0.2.2:8080` as the URL.
* Run `adb reverse tcp:8080 tcp:8080` and `adb reverse tcp:8083 tcp:8083` from your console.

## Google Maps Configuration

### iOS

See [Integrate the API Key into an iOS Project](#integrate-the-api-key-into-an-ios-project).

### Android

To configure Google Maps functionality, do the following:

* To run Android a FastLane script containing an API key, please define the variables `FIREBASE_API_KEY_1` and `FIREBASE_API_KEY_2` before internal lane. This values can be find in the Firebase file when downloading it from the Firebase website. If you run it manually in Android Studio, change the API keys in the `google-services.json` file.

## FAQ

### Android Syncing Breaks

There are a number of reasons why syncing would fail. Please consult the sections below depending on your use case.

#### Dependency Missing or was Falsely Imported

We are trying to keep master working, but something might go wrong from time to time. If a dependency is missing or was falsely important due to developer error, we recommend consulting the build logs. The build logs should point exactly to the offending files, allowing you to fix the issue and resync.

#### Android Studio Fails to Load NPM modules

If the project explorer does not list any of the NPM modules imported, confirm whether one of the following is true:

* `npm i` has not been run yet.
   * Fix: run `npm i` as directed above. 
* Android Studio caches are not functioning as intended
   * Fix: run the following commands:
      * `File -> Invalidate Caches / Restart`
      * `Build -> Clean Project`

As a last resort, delete the following folders relative to the project's directory:

1. Delete the `.gradle` folder.
1. Delete the `.idea` folder.
1. Delete both `build` folders in `/app` and `/mendixNative`.
1. Restart Android Studio and open the project.

#### Windows Long Path Limitation

When building on Windows, the NDK build step generates extremely long paths that might break the build. A possible indication of this problem is errors in the form of "can't find directory or file in `c:\<extremely long path name>`".

To fix this issue, do the following:

1. Open the top level `build.gradle` file.
1. Search for line `allProject { ... }`.
1. Add `buildDir = c:/tmp/${rootProject.name}/${project.name}` after the first `{`.

From now on the output of the builds is being generated in the build directory provided. So if you are looking for the generated APKs, then look there.

#### Android NDK Cannot be Found

For errors that point to the React Native Gradle files or native compilation, React Native probably cannot find your NDK installation.
The easiest way to fix it is to add the path to the NDK to your `PATH`:

Open `~/.bash_profile` or `~/.zshrc`:

```bash
export ANDROID_NDK="~/Library/Android/sdk/ndk/*add-your-ndk-version-number*"
export PATH=$PATH:$ANDROID_NDK
```

## Contribution Guide

For deeper information on the best contributions, see the following:

1. See general recommendations located in the [MIN repo's README.md](https://github.com/mendix/make-it-native).
1. If the merge request contains changes that impact users, then the merge request should include an update to `CHANGELOG.ios.txt` or `CHANGELOG.android.txt`

For example

```
- We deprecated MxAgent. Use the Core.metrics() API instead.
- We upgraded the embedded database HSQLDB to version 2.6.1.
```

## Sample Apps

### Updating Sample App Bundles and Assets

To update sample app bundles and assets, see the sections below for instructions based on platform.

#### Android

In `android > app > src > main > assets` (from here on referred to as (A)) there is a `sampleapps.zip` file.

Once decompressed, you will find folders representing sample apps. Each folder's name can be arbitrary, but it must match up with an `id` from `sample_apps.json` in (A).

The file `sample_apps.json` file describes each sample app and contains information for those sample apps. Follow the steps below
to update the Android developer app bundle and assets:

1. Unzip `sampleapps.zip`.
1. Find the folder for the sample app you want to update—reference `sample_apps.json`.
1. `cd` to this folder.
1. In (A), replace `index.android.bundle` with the file located in [Android Bundle](#android-bundle).
1. In (A), delete all other folders (and any files) and replace with contents located in [Android Assets](#android-assets).
1. The app thumbnail can be updated by substituting the existing *splash.png* file located in the app's root folder.
1. Zip the app folders by selecting all of them and then zip all app folders (rather than zipping the parent directory). The zipped folder should be called `sampleapps.zip`. Make sure that the root content of the `.zip` is each sample app folder.
1. In (A), open `sample_apps.json` and bump the version.

See [Generating iOS & Android Native Bundles and Assets](#generate-native-bundles) for details on generating a project's bundles and assets.

#### iOS

In `ios > DeveloperApp > SampleApps > Bundles` there are folders that represent each sample app.

The folder name can be arbitrary. The `config.json` file describes each sample app, and each object's `id` property matches the folder name and provides details about the sample app. Follow the steps below to update the iOS developer app bundle and assets:

1. Find the folder for the sample app you want to update—reference `config.json`.
1. `cd` to this folder
1. Replace the `index.bundle` file with the updated one from [iOS Bundle](#ios-bundle). Note: make sure to rename the filename to *index.bundle*, as it is usually **index.ios.bundle**.
1. Clean the contents of the `assets` folder.
1. Copy all content from [iOS Assets](#ios-assets) into the `assets` folder.

See [Generating iOS & Android Native Bundles and Assets](#generate-native-bundles) for details on generating a project's bundles and assets.

## Generating iOS & Android Native Bundles and Assets {#generate-native-bundles}

### Using Native Builder UI (also creates native apps to use for testing)

If using Native Builder UI (which also creates native apps to use for testing), do the following to generate iOS & Android native bundles and assets:

1. In Studio Pro, click **App** > **Build Native Mobile App**.
1. Click **Configure app for local building**.
1. (Build type) Select a disk location for the native app source code.
1. (Build type) Disable GitHub.
1. (Splash screens / App icon / Custom fonts) Use the default splash screen and app icons and no custom fonts (because we need the JavaScript bundle and project assets, this step isn't important but required).
1. (App details) Select **Portrait** and **Landscape** for app's **orientation selection**.
1. (App details) Select **Phones** and **Tablets** for app's **Device targets selection**.
1. (App capabilities) Disable all capabilities.
1. (App capabilities) If your project contains a widget or action that requires a Google API key, add it.
1. (Configure app locally) Enter in a version number.
1. (Configure app locally) Enter in a runtime URL—if you want to test the native app, enter an appropriate runtime URL.
1. Click **Configure locally**.

The native app's source code will be in the disk location selected in step 3. In your Mendix Project directory, in
**deployment** > **native** > **bundle** there will be both the Android and iOS bundles and assets.

### Using Studio Pro in Dev Mode

To generate native bundles and assets while using Studio Pro in developer mode, do the following:

1. Add `--enable-dev-mode` in the launch options for Studio Pro executable.
1. In the **DEV** menu in the topbar, under `NativeUI` click `Native Packager settings` then enable the native bundles to be created during deployment.
1. Run the Mendix project.

In your Mendix Project directory, in **deployment** > **native** > **bundle** you will find both the Android and iOS bundles and assets.

### Bundle and Asset Location

In your Mendix project folder you will find the files listed below depending on your platform.

#### Android Bundle {#android-bundle}

In **deployment** > **native** > **bundle** > **android** > **assets** > **index.android.bundle**

#### Android Assets {#android-assets}

In **deployment** > **native** > **bundle** > **android** > **res** > **(all folders and files)**

#### iOS Bundle {#ios-bundle}

In **deployment** > **native** > **bundle** > **iOS** > **index.ios.bundle**

#### iOS Assets {#ios-assets}

In **deployment** > **native** > **bundle** > **iOS** > **assets** > **(all folders and files)**
