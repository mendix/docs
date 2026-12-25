---
title: "Build a Mendix Native App with GitHub Actions"
linktitle: "Build with GitHub Actions"
url: /refguide/mobile/distributing-mobile-apps/building-native-apps/github-actions/
weight: 80
description: "Describes how to build, sign, and publish a Mendix native app to Google Play and the App Store with GitHub Actions and fastlane."
---

## Introduction

[GitHub Actions](https://docs.github.com/en/actions) can build your Mendix native app in the GitHub repository that Mendix Native Mobile Builder creates for it. This how-to adds a workflow to that repository. The workflow builds signed Android and iOS apps every time Native Mobile Builder updates the repository. When you run it manually, it can also publish your app to a Google Play track or to TestFlight. The workflow uses [fastlane](https://docs.fastlane.tools/) for signing, version numbers, and store uploads.

This how-to shows you how to do the following:

* Prepare the signing files and store access for Android and iOS
* Store them as secrets in your GitHub repository
* Add the workflow files to your app's repository
* Build your app and publish it to testing tracks, TestFlight, and production

{{% alert color="info" %}}
This documentation is provided as a guide only. Mendix offers support if issues arise with the Mendix build process itself, but cannot provide support for problems related to GitHub Actions, fastlane, or other third-party tools described in this guide.
{{% /alert %}}

{{% alert color="info" %}}
Native Mobile Builder creates private repositories. Workflow runs in private repositories use the GitHub Actions minutes included in your GitHub plan, and minutes on macOS runners, which the iOS build needs, count at a higher rate. For details, see [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions).
{{% /alert %}}

## Prerequisites {#prerequisites}

Before starting this how-to, make sure you have the following:

* A Mendix app with a native mobile profile in Studio Pro 11
* The native template repository of your app on GitHub. To create it, follow [Using Mendix Native Mobile Builder to Set Up Your Local App](/refguide/mobile/distributing-mobile-apps/building-native-apps/native-build-locally/#using-mendix-native-mobile-builder-to-set-up-your-local-app) with the GitHub service enabled.
* Admin access to that repository, to add secrets
* Optionally, [GitHub CLI](https://cli.github.com/) (`gh`), to add secrets from the command line

For iOS, you also need the following:

* Membership in the [Apple Developer Program](https://developer.apple.com/programs/)
* A Mac with Keychain Access, to create and export the distribution certificate
* To upload to TestFlight: an app in [App Store Connect](https://appstoreconnect.apple.com/) with the app identifier you set in Native Mobile Builder as its bundle ID

For Android, you also need the following:

* A [Google Play developer account](https://play.google.com/console/signup)
* To upload to Google Play: an app in Play Console with the app identifier you set in Native Mobile Builder as its package name, and a first release that you uploaded manually in Play Console. Google Play only accepts uploads through its API after the first release.

## Understanding the Workflow {#understanding-the-workflow}

You add three files to your app's repository:

| File | Purpose |
| --- | --- |
| `.github/workflows/build-native-app.yml` | The workflow. It defines when builds run, which machines they use, and which secrets they receive. |
| `fastlane/Fastfile` | The build steps for Android and iOS: version numbers, signing, building, and uploading. |
| `fastlane/Gemfile` | Installs fastlane together with the CocoaPods version that the native template uses. |

The workflow runs in two ways:

* **On every push to the `master` branch** – This includes the commits Native Mobile Builder makes when it updates your app. The workflow builds a signed Android App Bundle (AAB), a signed APK, and a signed iOS app (IPA), and keeps them as workflow artifacts for 14 days. Nothing is uploaded to a store.
* **When you run it manually** – You choose the platforms, and whether to upload to a Google Play track or to TestFlight. Only these runs receive the store credentials.

Each build applies your app's configuration with `npm run configure`, the same command you run for a local build. The version and build number come from the `config.json` file that Native Mobile Builder writes. When the workflow uploads to a store, it first asks the store for the highest build number in use, and uses the next one. For details, see [Managing Versions and Build Numbers](#versions-build-numbers).

Native Mobile Builder only updates the files that belong to the native template and your app's configuration, so it keeps the files you add. If you turn on **Recreate Repository** when you build your app in Native Mobile Builder, it replaces the `master` branch, and you must add the files again.

## Preparing Signing Files and Store Access {#preparing-signing-files}

Apps that you distribute through a store must be signed. The workflow also needs credentials to upload to Google Play and App Store Connect. Prepare the files for the platforms you target, and keep them in a safe place outside the repository, such as your team's password manager.

### Preparing iOS Signing Files {#ios-signing-files}

To create the iOS signing files, do the following:

1. In [Certificates, Identifiers & Profiles](https://developer.apple.com/account/resources/identifiers/list), make sure an App ID exists with your app identifier as its bundle ID. To create one, click **+**, choose **App IDs** and **App**, and enter the app identifier as an explicit bundle ID. If your app uses push notifications, enable the **Push Notifications** capability for it.
1. Create an **Apple Distribution** certificate, if your team does not have one yet. On your Mac, open Keychain Access and choose **Keychain Access** > **Certificate Assistant** > **Request a Certificate From a Certificate Authority**, and save the request to disk. Then, in [Certificates](https://developer.apple.com/account/resources/certificates/list), click **+**, choose **Apple Distribution**, upload the request, and download the certificate. Double-click the downloaded file to add it to your keychain.
1. Export the certificate. In Keychain Access, open **My Certificates**, right-click the **Apple Distribution** certificate, and choose **Export**. Save it as a *.p12* file and set a strong password. The certificate must show a private key underneath it; only the Mac that created the request has that key.
1. Create a provisioning profile. In [Profiles](https://developer.apple.com/account/resources/profiles/list), click **+**, choose **App Store Connect** under **Distribution**, select your App ID and the distribution certificate, and download the profile. The workflow reads the profile name from the file, so you can choose any name.

### Connecting to App Store Connect {#app-store-connect}

The workflow uploads to TestFlight with an App Store Connect API key. To create one, do the following:

1. In [App Store Connect](https://appstoreconnect.apple.com/), go to **Users and Access** > **Integrations** > **App Store Connect API** > **Team Keys**.
1. Click **+**, enter a name, and select the **App Manager** access role.
1. Download the *.p8* key file. Apple lets you download it only once.
1. Note the **Key ID** of the new key and the **Issuer ID** shown above the list of keys.

### Preparing the Android Upload Key {#android-upload-key}

Google Play signs your app with its own app signing key. You sign each upload with an upload key that you keep. To create an upload key, run the following command with the Java `keytool`, or [use Android Studio](https://developer.android.com/studio/publish/app-signing#generate-key):

```sh
keytool -genkeypair -v -keystore upload.keystore -storetype PKCS12 -alias upload -keyalg RSA -keysize 2048 -validity 10000
```

The command asks for a keystore password. Note the password and the alias (`upload` in this example). If your app is already on Google Play, use its existing upload key instead.

### Connecting to Google Play {#google-play}

The workflow uploads to Google Play with a Google Cloud service account. To set one up, do the following:

1. In the [Google Cloud console](https://console.cloud.google.com/), select or create a project, and enable the **Google Play Android Developer API** for it.
1. Go to **IAM & Admin** > **Service Accounts** and create a service account. It does not need any Google Cloud roles.
1. Open the service account, go to **Keys** > **Add key** > **Create new key**, choose **JSON**, and download the key file.
1. In [Play Console](https://play.google.com/console/), go to **Users and permissions** and click **Invite new users**. Enter the email address of the service account.
1. Under **App permissions**, add your app and grant **View app information (read-only)** and **Release apps to testing tracks**. To publish to production from the workflow, also grant **Release to production, exclude devices, and use Play App Signing**.
1. Send the invitation. It can take a while before the permissions are active.

## Adding Secrets to GitHub {#adding-secrets}

The workflow reads the signing files and credentials from [GitHub Actions secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets). Secret values are encrypted and hidden in workflow logs. Binary files, such as the keystore, are stored as base64 text.

Add the following repository secrets for the platforms you target.

| Secret | Value | Used for |
| --- | --- | --- |
| `ANDROID_KEYSTORE_BASE64` | The upload keystore, base64-encoded | Android builds |
| `ANDROID_KEYSTORE_PASSWORD` | The keystore password | Android builds |
| `ANDROID_KEY_PASSWORD` | The key password; for PKCS12 keystores, the same as the keystore password | Android builds |
| `GOOGLE_PLAY_JSON_KEY` | The contents of the service account JSON key file | Google Play uploads |
| `IOS_DISTRIBUTION_CERT_P12_BASE64` | The distribution certificate *.p12* file, base64-encoded | iOS builds |
| `IOS_DISTRIBUTION_CERT_PASSWORD` | The *.p12* password | iOS builds |
| `IOS_APPSTORE_PROFILE_BASE64` | The provisioning profile, base64-encoded | iOS builds |
| `APP_STORE_CONNECT_API_KEY_ID` | The key ID | TestFlight uploads |
| `APP_STORE_CONNECT_API_ISSUER_ID` | The issuer ID | TestFlight uploads |
| `APP_STORE_CONNECT_API_KEY_BASE64` | The *.p8* key file, base64-encoded | TestFlight uploads |

For Android, also add the following repository variable. Variables are not encrypted, so use them only for values that are not sensitive.

| Variable | Value | Used for |
| --- | --- | --- |
| `ANDROID_KEY_ALIAS` | The key alias, for example `upload` | Android builds |

To add the secrets in the browser, go to your repository's **Settings** > **Secrets and variables** > **Actions** and click **New repository secret** for each one. For the base64-encoded values, first convert the file to base64 text. To add the variable, open the **Variables** tab of the same page and click **New repository variable**.

With GitHub CLI, run the following commands in the folder with your files. Replace `OWNER/REPOSITORY` with your repository, and the file names with yours. Commands without a value prompt for it without showing what you type.

On macOS or Linux:

```sh
base64 -i upload.keystore | gh secret set ANDROID_KEYSTORE_BASE64 --repo OWNER/REPOSITORY
gh secret set ANDROID_KEYSTORE_PASSWORD --repo OWNER/REPOSITORY
gh variable set ANDROID_KEY_ALIAS --repo OWNER/REPOSITORY --body upload
gh secret set ANDROID_KEY_PASSWORD --repo OWNER/REPOSITORY
gh secret set GOOGLE_PLAY_JSON_KEY --repo OWNER/REPOSITORY < service-account.json

base64 -i distribution.p12 | gh secret set IOS_DISTRIBUTION_CERT_P12_BASE64 --repo OWNER/REPOSITORY
gh secret set IOS_DISTRIBUTION_CERT_PASSWORD --repo OWNER/REPOSITORY
base64 -i appstore.mobileprovision | gh secret set IOS_APPSTORE_PROFILE_BASE64 --repo OWNER/REPOSITORY
gh secret set APP_STORE_CONNECT_API_KEY_ID --repo OWNER/REPOSITORY
gh secret set APP_STORE_CONNECT_API_ISSUER_ID --repo OWNER/REPOSITORY
base64 -i AuthKey_KEY_ID.p8 | gh secret set APP_STORE_CONNECT_API_KEY_BASE64 --repo OWNER/REPOSITORY
```

On Windows, in PowerShell, convert a file to base64 like this, and use the same `gh secret set` commands for the other secrets:

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("upload.keystore")) | gh secret set ANDROID_KEYSTORE_BASE64 --repo OWNER/REPOSITORY
```

{{% alert color="info" %}}
GitHub replaces every occurrence of a secret value in workflow logs with `***`. Do not store short or common words as secrets, because they make the logs hard to read.
{{% /alert %}}

{{% alert color="warning" %}}
Anyone with write access to the repository can run the workflow manually, and can change workflow files to read the secrets. Give write access only to people who are allowed to sign and publish your app. To require approval for store uploads, see [Protecting Store Uploads](#protecting-store-uploads).
{{% /alert %}}

## Adding the Workflow Files {#adding-workflow-files}

Add the following three files to the `master` branch of your app's repository. You can create them in the GitHub web interface with **Add file** > **Create new file**, or commit them from a local clone.

The **Run workflow** button only appears after the workflow file is on the default branch, which is `master` for repositories that Native Mobile Builder creates.

### Fastlane Gemfile {#fastlane-gemfile}

Create `fastlane/Gemfile` with the following contents. It includes the native template's own `Gemfile`, so updates of the native template keep working:

```ruby
# Ruby gems for the GitHub Actions workflow.
# Includes the native template's own Gemfile (CocoaPods), so template updates keep working.
eval_gemfile File.join(__dir__, "..", "Gemfile")

gem "fastlane"
```

### Fastfile {#fastfile}

Create `fastlane/Fastfile` with the following contents. It has one `build` lane for each platform:

* The **Android** lane signs the `appstoreRelease` variant with your upload key, and uploads the App Bundle to the chosen Google Play track.
* The **iOS** lane imports the distribution certificate into a temporary keychain that it deletes afterwards. It then signs the `nativeTemplate` target with your provisioning profile, and uploads the IPA to TestFlight. Signing settings only change on the build machine, not in your repository.

```ruby
# Builds, signs, and publishes the Mendix native app on GitHub Actions.
# Run from the repository root, for example: bundle exec fastlane android build track:internal
require "json"
require "securerandom"

# Lane code runs in the fastlane folder, so the repository root is one level up
ROOT = File.expand_path("..")
CONFIG_PATH = File.join(ROOT, "config.json")
ARTIFACTS_PATH = File.join(ROOT, "artifacts")

# config.json is written by Mendix Native Mobile Builder
def app_config
  JSON.parse(File.read(CONFIG_PATH))
end

# Stores the build number in config.json and applies the configuration to the native projects.
# npm run configure sets versionCode/versionName (Android) and CFBundleVersion/CFBundleShortVersionString (iOS).
def configure_app(build_number)
  config = app_config
  config["buildNumber"] = build_number
  File.write(CONFIG_PATH, "#{JSON.pretty_generate(config)}\n")
  Dir.chdir(ROOT) { sh("npm", "run", "configure") }
end

def require_env(*names)
  names.each { |name| UI.user_error!("#{name} is not set") if ENV[name].to_s.empty? }
end

def require_file(env_name)
  path = File.expand_path(ENV[env_name].to_s)
  UI.user_error!("File not found: set #{env_name}") unless File.file?(path)
  path
end

platform :android do
  desc "Build a signed Android App Bundle (AAB) and APK, and optionally upload the AAB to Google Play"
  desc "Options: track (none, internal, alpha, beta, production), rollout (0-1, production only), dry_run"
  lane :build do |options|
    track = (options[:track] || "none").to_s
    upload = track != "none"
    dry_run = options[:dry_run].to_s == "true"
    package_name = app_config["appIdentifier"]
    keystore_path = require_file("ANDROID_KEYSTORE_PATH")
    require_env("ANDROID_KEYSTORE_PASSWORD", "ANDROID_KEY_ALIAS", "ANDROID_KEY_PASSWORD")

    # The workflow only passes the Google Play key to manual runs that upload
    use_play = !ENV["SUPPLY_JSON_KEY_DATA"].to_s.empty?
    UI.user_error!("Uploading to Google Play needs the GOOGLE_PLAY_JSON_KEY secret") if upload && !use_play && !dry_run

    # Version code: one more than the highest on any Google Play track, or the value in config.json
    version_code = app_config["buildNumber"].to_i
    if use_play
      play_version_codes = %w[production beta alpha internal].flat_map do |play_track|
        Array(google_play_track_version_codes(package_name: package_name, track: play_track)).compact.map(&:to_i)
      end
      version_code = [version_code, *play_version_codes].max + 1
    end
    UI.message("Building #{package_name} #{app_config['appVersion']} (#{version_code})")
    configure_app(version_code)

    gradle(
      project_dir: File.join(ROOT, "android"),
      tasks: ["bundleAppstoreRelease", "assembleAppstoreRelease"],
      flags: "--stacktrace",
      print_command: false, # keeps the signing passwords out of the log
      properties: {
        "android.injected.signing.store.file" => keystore_path,
        "android.injected.signing.store.password" => ENV["ANDROID_KEYSTORE_PASSWORD"],
        "android.injected.signing.key.alias" => ENV["ANDROID_KEY_ALIAS"],
        "android.injected.signing.key.password" => ENV["ANDROID_KEY_PASSWORD"],
      },
    )
    aab_path = lane_context[SharedValues::GRADLE_AAB_OUTPUT_PATH]
    FileUtils.mkdir_p(ARTIFACTS_PATH)
    FileUtils.cp([aab_path, *lane_context[SharedValues::GRADLE_ALL_APK_OUTPUT_PATHS]], ARTIFACTS_PATH)

    next unless upload
    if dry_run
      UI.important("dry_run: skipping the upload to the Google Play #{track} track")
      next
    end

    rollout = options[:rollout].to_s.empty? ? 1.0 : options[:rollout].to_f
    staged = track == "production" && rollout < 1
    supply(
      package_name: package_name,
      track: track,
      aab: aab_path,
      release_status: staged ? "inProgress" : "completed",
      rollout: staged ? rollout.to_s : nil,
      skip_upload_apk: true,
      skip_upload_metadata: true,
      skip_upload_changelogs: true,
      skip_upload_images: true,
      skip_upload_screenshots: true,
    )
  end
end

platform :ios do
  desc "Build a signed App Store IPA, and optionally upload it to TestFlight"
  desc "Options: destination (none, testflight), groups (external TestFlight groups, comma-separated), dry_run"
  lane :build do |options|
    destination = (options[:destination] || "none").to_s
    upload = destination == "testflight"
    groups = options[:groups].to_s.split(",").map(&:strip).reject(&:empty?)
    dry_run = options[:dry_run].to_s == "true"
    bundle_id = app_config["appIdentifier"]
    certificate_path = require_file("IOS_DISTRIBUTION_CERT_PATH")
    profile_path = require_file("IOS_APPSTORE_PROFILE_PATH")
    require_env("IOS_DISTRIBUTION_CERT_PASSWORD")

    # The workflow only passes the App Store Connect API key to manual runs that upload
    use_app_store_connect = !ENV["APP_STORE_CONNECT_API_KEY_KEY_ID"].to_s.empty?
    if upload && !use_app_store_connect && !dry_run
      UI.user_error!("Uploading to TestFlight needs the App Store Connect API key secrets")
    end
    app_store_connect_api_key(is_key_content_base64: true) if use_app_store_connect

    # Build number: one more than the highest TestFlight build of any version, or the value in config.json
    build_number = app_config["buildNumber"].to_i
    if use_app_store_connect
      build_number = [
        build_number,
        latest_testflight_build_number(app_identifier: bundle_id, initial_build_number: 0).to_i,
        latest_testflight_build_number(app_identifier: bundle_id, version: app_config["appVersion"], initial_build_number: 0).to_i,
      ].max + 1
    end
    UI.message("Building #{bundle_id} #{app_config['appVersion']} (#{build_number})")
    configure_app(build_number)
    cocoapods(podfile: File.join(ROOT, "ios", "Podfile"))

    # Temporary keychain that holds only the distribution certificate; deleted at the end
    keychain_name = "ci-signing"
    keychain_password = SecureRandom.hex(32)
    delete_keychain(name: keychain_name) if File.exist?(File.expand_path("~/Library/Keychains/#{keychain_name}-db"))
    create_keychain(name: keychain_name, password: keychain_password, unlock: true, timeout: 0, default_keychain: false, add_to_search_list: true)
    begin
      import_certificate(
        certificate_path: certificate_path,
        certificate_password: ENV["IOS_DISTRIBUTION_CERT_PASSWORD"],
        keychain_name: keychain_name,
        keychain_password: keychain_password,
      )
      install_provisioning_profile(path: profile_path)
      profile = FastlaneCore::ProvisioningProfile.parse(profile_path)

      # Manual signing for the app target only; this changes the project on the build machine, not in the repository
      update_code_signing_settings(
        path: File.join(ROOT, "ios", "nativeTemplate.xcodeproj"),
        use_automatic_signing: false,
        team_id: profile["TeamIdentifier"].first,
        targets: ["nativeTemplate"],
        build_configurations: ["Release"],
        code_sign_identity: "Apple Distribution",
        profile_name: profile["Name"],
      )

      gym(
        workspace: File.join(ROOT, "ios", "NativeTemplate.xcworkspace"),
        scheme: "nativeTemplate",
        configuration: "Release",
        export_method: "app-store-connect",
        export_options: { provisioningProfiles: { bundle_id => profile["Name"] } },
        output_directory: ARTIFACTS_PATH,
        output_name: "app",
      )

      next unless upload
      if dry_run
        UI.important("dry_run: skipping the upload to TestFlight")
        next
      end

      upload_to_testflight(
        ipa: File.join(ARTIFACTS_PATH, "app.ipa"),
        skip_submission: groups.empty?,
        # Distributing to external groups waits for Apple's processing and submits the build for Beta App Review
        skip_waiting_for_build_processing: groups.empty?,
        distribute_external: groups.any?,
        groups: groups.any? ? groups : nil,
        changelog: groups.any? ? "Build #{app_config['appVersion']} (#{build_number})" : nil,
      )
    ensure
      delete_keychain(name: keychain_name)
    end
  end
end
```

### Workflow {#workflow}

Create `.github/workflows/build-native-app.yml` with the following contents:

```yaml
name: Build Native App

# Builds signed Android and iOS apps with fastlane (fastlane/Fastfile).
# - Every push to master (for example, from Mendix Native Mobile Builder) builds signed apps without uploading them.
# - Run the workflow manually to upload to Google Play or TestFlight. Only these runs receive the store credentials.

on:
  push:
    branches: [master]
  workflow_dispatch:
    inputs:
      platforms:
        description: "Platforms"
        type: choice
        options: [both, android, ios]
        default: both
      android_track:
        description: "Google Play track (none = build only, alpha = closed testing, beta = open testing)"
        type: choice
        options: [none, internal, alpha, beta, production]
        default: none
      android_rollout:
        description: "Production rollout (share of users, for example 0.1 for 10%)"
        type: string
        default: "1"
      ios_destination:
        description: "TestFlight (testflight = upload the iOS app)"
        type: choice
        options: [none, testflight]
        default: none
      ios_external_groups:
        description: "External TestFlight groups (optional, comma-separated)"
        type: string
        default: ""
      dry_run:
        description: "Dry run (build and sign, but skip the upload)"
        type: boolean
        default: false

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}-${{ github.event_name }}
  # A newer push replaces an older push build; manual runs (uploads) are never cancelled
  cancel-in-progress: ${{ github.event_name == 'push' }}

env:
  BUNDLE_GEMFILE: ${{ github.workspace }}/fastlane/Gemfile
  FASTLANE_SKIP_UPDATE_CHECK: "1"
  FASTLANE_HIDE_CHANGELOG: "1"

jobs:
  android:
    name: Android
    if: github.event_name == 'push' || inputs.platforms != 'ios'
    runs-on: ubuntu-latest
    timeout-minutes: 90
    steps:
      # The Android build needs more disk space than the runner has free, so remove preinstalled tools it does not use
      - name: Free disk space
        run: |
          sudo rm -rf /usr/share/dotnet /usr/local/.ghcup /opt/ghc /opt/hostedtoolcache/CodeQL /usr/local/share/boost /usr/share/swift /usr/local/share/powershell /usr/local/share/chromium /opt/az
          sudo docker image prune --all --force > /dev/null
          df -h /

      - uses: actions/checkout@v7

      - uses: actions/setup-node@v7
        with:
          node-version-file: .nvmrc
          cache: npm

      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: "17"
          cache: gradle

      - uses: ruby/setup-ruby@v1
        with:
          ruby-version: "3.4"
          bundler-cache: true

      - name: Install npm packages
        run: npm ci

      - name: Decode upload keystore
        env:
          ANDROID_KEYSTORE_BASE64: ${{ secrets.ANDROID_KEYSTORE_BASE64 }}
        run: |
          if [ -z "$ANDROID_KEYSTORE_BASE64" ]; then echo "::error::Secret ANDROID_KEYSTORE_BASE64 is not set"; exit 1; fi
          echo "$ANDROID_KEYSTORE_BASE64" | base64 --decode > "$RUNNER_TEMP/upload.keystore"

      - name: Build and upload
        env:
          ANDROID_KEYSTORE_PATH: ${{ runner.temp }}/upload.keystore
          ANDROID_KEYSTORE_PASSWORD: ${{ secrets.ANDROID_KEYSTORE_PASSWORD }}
          ANDROID_KEY_ALIAS: ${{ vars.ANDROID_KEY_ALIAS }}
          ANDROID_KEY_PASSWORD: ${{ secrets.ANDROID_KEY_PASSWORD }}
          # Store credentials are only passed to manual runs that upload
          SUPPLY_JSON_KEY_DATA: ${{ github.event_name == 'workflow_dispatch' && inputs.android_track != 'none' && secrets.GOOGLE_PLAY_JSON_KEY || '' }}
          TRACK: ${{ inputs.android_track || 'none' }}
          ROLLOUT: ${{ inputs.android_rollout || '1' }}
          DRY_RUN: ${{ inputs.dry_run || false }}
        run: bundle exec fastlane android build track:"$TRACK" rollout:"$ROLLOUT" dry_run:"$DRY_RUN"

      - uses: actions/upload-artifact@v7
        with:
          name: android
          path: |
            artifacts/*.aab
            artifacts/*.apk
          if-no-files-found: error
          retention-days: 14

  ios:
    name: iOS
    if: github.event_name == 'push' || inputs.platforms != 'android'
    runs-on: macos-26
    timeout-minutes: 90
    env:
      XCODE_VERSION: "26.4"
      # fastlane reads the Xcode build settings first; the default 3-second timeout is too short on hosted runners
      FASTLANE_XCODEBUILD_SETTINGS_TIMEOUT: "120"
      FASTLANE_XCODEBUILD_SETTINGS_RETRIES: "4"
    steps:
      - uses: actions/checkout@v7

      - name: Select Xcode
        run: |
          XCODE_APP=$(ls -d /Applications/Xcode_${XCODE_VERSION}*.app 2>/dev/null | sort -V | tail -1)
          if [ -z "$XCODE_APP" ]; then echo "::error::Xcode $XCODE_VERSION is not installed on this runner"; ls -d /Applications/Xcode*.app; exit 1; fi
          sudo xcode-select -s "$XCODE_APP/Contents/Developer"
          xcodebuild -version

      - uses: actions/setup-node@v7
        with:
          node-version-file: .nvmrc
          cache: npm

      - uses: ruby/setup-ruby@v1
        with:
          ruby-version: "3.4"
          bundler-cache: true

      - name: Install npm packages
        run: npm ci

      - uses: actions/cache@v6
        with:
          path: ios/Pods
          key: pods-${{ runner.os }}-${{ hashFiles('ios/Podfile.lock', 'package-lock.json') }}

      - name: Decode signing certificate and provisioning profile
        env:
          IOS_DISTRIBUTION_CERT_P12_BASE64: ${{ secrets.IOS_DISTRIBUTION_CERT_P12_BASE64 }}
          IOS_APPSTORE_PROFILE_BASE64: ${{ secrets.IOS_APPSTORE_PROFILE_BASE64 }}
        run: |
          if [ -z "$IOS_DISTRIBUTION_CERT_P12_BASE64" ]; then echo "::error::Secret IOS_DISTRIBUTION_CERT_P12_BASE64 is not set"; exit 1; fi
          if [ -z "$IOS_APPSTORE_PROFILE_BASE64" ]; then echo "::error::Secret IOS_APPSTORE_PROFILE_BASE64 is not set"; exit 1; fi
          echo "$IOS_DISTRIBUTION_CERT_P12_BASE64" | base64 --decode > "$RUNNER_TEMP/distribution.p12"
          echo "$IOS_APPSTORE_PROFILE_BASE64" | base64 --decode > "$RUNNER_TEMP/appstore.mobileprovision"

      - name: Build and upload
        env:
          IOS_DISTRIBUTION_CERT_PATH: ${{ runner.temp }}/distribution.p12
          IOS_DISTRIBUTION_CERT_PASSWORD: ${{ secrets.IOS_DISTRIBUTION_CERT_PASSWORD }}
          IOS_APPSTORE_PROFILE_PATH: ${{ runner.temp }}/appstore.mobileprovision
          # Store credentials are only passed to manual runs that upload
          APP_STORE_CONNECT_API_KEY_KEY_ID: ${{ github.event_name == 'workflow_dispatch' && inputs.ios_destination != 'none' && secrets.APP_STORE_CONNECT_API_KEY_ID || '' }}
          APP_STORE_CONNECT_API_KEY_ISSUER_ID: ${{ github.event_name == 'workflow_dispatch' && inputs.ios_destination != 'none' && secrets.APP_STORE_CONNECT_API_ISSUER_ID || '' }}
          APP_STORE_CONNECT_API_KEY_KEY: ${{ github.event_name == 'workflow_dispatch' && inputs.ios_destination != 'none' && secrets.APP_STORE_CONNECT_API_KEY_BASE64 || '' }}
          DESTINATION: ${{ inputs.ios_destination || 'none' }}
          GROUPS: ${{ inputs.ios_external_groups }}
          DRY_RUN: ${{ inputs.dry_run || false }}
        run: bundle exec fastlane ios build destination:"$DESTINATION" groups:"$GROUPS" dry_run:"$DRY_RUN"

      - uses: actions/upload-artifact@v7
        with:
          name: ios
          path: |
            artifacts/app.ipa
            artifacts/app.app.dSYM.zip
          if-no-files-found: error
          retention-days: 14
```

If you only target one platform, delete the job for the other platform (`android` or `ios`).

The Android job starts by removing preinstalled tools that the build does not use, such as .NET and CodeQL. The Android build needs more disk space than a standard runner has free, and without enough space, the workflow cannot save its build cache.

The `XCODE_VERSION` value selects the Xcode version for the iOS build. Choose a version that the [native template release notes](/releasenotes/mobile/native-template/) list for your native template version, and that the [macOS runner image](https://github.com/actions/runner-images#available-images) includes. Apple also requires a minimum Xcode version for App Store uploads, which it raises every year.

## Building Your App {#building-your-app}

After you add the files, every push to `master` starts a build. You can follow it on the **Actions** tab of your repository. The iOS job takes about 10 minutes. The Android job takes about 45 minutes, because it compiles native code for four processor architectures.

When a build finishes, download the signed apps from the **Artifacts** section of the workflow run:

* **android** – The App Bundle (*.aab*) for Google Play, and an APK that you can install on test devices
* **ios** – The signed IPA and its debug symbols (*.dSYM.zip*)

To build and publish manually, do the following:

1. On the **Actions** tab, select **Build Native App**.
1. Click **Run workflow** and choose the options:
    * **Platforms** – **both**, **android**, or **ios**
    * **Google Play track** – **none** to only build, or the track to upload to. For details, see [Publishing to Google Play](#publishing-google-play).
    * **Production rollout** – For a staged rollout on the production track, the share of users who get the update, for example `0.1` for 10%. Leave `1` to release to all users.
    * **TestFlight** – **testflight** to upload the iOS app. For details, see [Publishing to the App Store](#publishing-app-store).
    * **External TestFlight groups** – Optionally, the names of external tester groups to distribute the build to, separated by commas
    * **Dry run** – Builds and signs the apps, but skips the upload. Use it to test your setup.
1. Click **Run workflow**.

If a job fails because a download timed out, or a macOS job waits a long time for a runner and is then canceled, open the workflow run and click **Re-run failed jobs**.

## Publishing Your App {#publishing-your-app}

### Publishing to Google Play {#publishing-google-play}

Google Play has the following tracks. The workflow input uses the track names of the Google Play API:

| Track | Workflow input | Audience |
| --- | --- | --- |
| Internal testing | `internal` | Up to 100 testers that you invite. Releases are usually available within minutes. |
| Closed testing | `alpha` | Testers that you invite, for example by email list or Google Group |
| Open testing | `beta` | Anyone who joins the test from the Play Store |
| Production | `production` | All users. You can release to a share of users first with a staged rollout. |

A common way to publish is to upload each build to **internal**, test it, and then promote the same release in Play Console: go to **Test and release** > **Testing** > **Internal testing**, and choose **Promote release** for the release. Promoting does not need a new build. Google can review a release before it becomes available on a track.

{{% alert color="info" %}}
If you created a personal developer account after November 13, 2023, Google requires a closed test with at least 12 testers for at least 14 days before you can publish to production. For details, see [App testing requirements for new personal developer accounts](https://support.google.com/googleplay/android-developer/answer/14151465).
{{% /alert %}}

### Publishing to the App Store {#publishing-app-store}

When you choose **testflight**, the workflow uploads the IPA to App Store Connect. Apple then processes the build, which usually takes a few minutes, and sends you an email when it is ready:

* **Internal testers** – Up to 100 members of your App Store Connect team. Builds are available to them without App Review. To give every new build to a group automatically, turn on **Automatic Distribution** for the internal group in **TestFlight**.
* **External testers** – Up to 10,000 people that you invite by email or public link. The first build that you add to an external group goes to App Review; later builds might not need a full review. To distribute from the workflow, enter the group names in **External TestFlight groups**. The workflow then waits for processing and adds the build to the groups. Before you do this the first time, fill in the **Test Information** in **TestFlight**.

TestFlight builds expire after 90 days. When App Store Connect shows **Missing Compliance** for a build, answer the export compliance question for it in **TestFlight** before you distribute it.

To publish to the App Store, open your app in App Store Connect, add or select the version under **Distribution**, select the uploaded build in the **Build** section, click **Add for Review**, and submit the version for review. After a version is released, the next upload needs a higher app version. Set it in Native Mobile Builder.

## Protecting Store Uploads {#protecting-store-uploads}

By default, anyone who can run the workflow can upload to the stores. You can limit the store credentials to approved runs with a GitHub [environment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments). Which features you can use depends on your GitHub plan:

* **Required reviewers** – Each upload waits until one of up to six reviewers approves it. For private repositories, this requires GitHub Enterprise.
* **Deployment branches and environment secrets** – Only runs on `master` can read the store credentials. For private repositories, this requires GitHub Pro, GitHub Team, or GitHub Enterprise.

To protect store uploads, do the following:

1. In your repository, go to **Settings** > **Environments** and click **New environment**. Name it `store`.
1. Add the protection rules that your plan supports. Under **Deployment branches and tags**, select **Selected branches and tags** and add `master`. Under **Required reviewers**, add the people who approve uploads, and leave **Prevent self-review** off if you want to approve your own runs.
1. Under **Environment secrets**, add `GOOGLE_PLAY_JSON_KEY`, `APP_STORE_CONNECT_API_KEY_ID`, `APP_STORE_CONNECT_API_ISSUER_ID`, and `APP_STORE_CONNECT_API_KEY_BASE64`, and delete them from the repository secrets.
1. In `.github/workflows/build-native-app.yml`, add an `environment` line to each job, below `timeout-minutes`:

    ```yaml
    # In the android job
    environment: ${{ github.event_name == 'workflow_dispatch' && inputs.android_track != 'none' && 'store' || '' }}

    # In the ios job
    environment: ${{ github.event_name == 'workflow_dispatch' && inputs.ios_destination != 'none' && 'store' || '' }}
    ```

Builds without an upload do not use the environment. If you added required reviewers, runs that upload show **Waiting** until a reviewer approves them with **Review deployments** in the workflow run.

## Managing Versions and Build Numbers {#versions-build-numbers}

The app version, such as 1.2.0, is the version your users see. Set it in Native Mobile Builder. The stores require a new, higher build number for each upload, so the workflow sets the build number as follows:

* **Uploads** – The highest build number in the store plus one. For Google Play, the workflow checks all four tracks. For TestFlight, it checks the builds of all versions.
* **Builds without an upload** – The build number in `config.json`, as set in Native Mobile Builder

The workflow only changes the build number on the build machine, so your repository keeps the values from Native Mobile Builder.

## Renewing Signing Files {#renewing-signing-files}

Some signing files expire. When one expires, iOS builds or uploads fail, so renew them in time:

| File | Expires | When it expires |
| --- | --- | --- |
| Apple distribution certificate | One year after you create it | Create a new certificate, export it, and update the profile to use it. Then update `IOS_DISTRIBUTION_CERT_P12_BASE64`, `IOS_DISTRIBUTION_CERT_PASSWORD`, and `IOS_APPSTORE_PROFILE_BASE64`. |
| App Store provisioning profile | When its certificate expires, or one year after you create it | In **Profiles**, edit the profile, select a valid certificate, download it again, and update `IOS_APPSTORE_PROFILE_BASE64`. |
| Apple Developer Program membership | Every year | Renew the membership. Certificates and profiles stop working when it lapses. |
| App Store Connect API key | Does not expire | Rotate it when it may have leaked. Create a new key, update the three `APP_STORE_CONNECT_API_*` secrets, and then revoke the old key. |
| Google Play service account key | Does not expire, unless your Google Cloud organization sets an expiry | Rotate it when it may have leaked. Create a new JSON key, update `GOOGLE_PLAY_JSON_KEY`, and then delete the old key in Google Cloud. |
| Android upload key | After the validity you chose when you created it; Google recommends at least 25 years | If it is lost or leaked, request an upload key reset in Play Console under **Test and release** > **App integrity**. |

Do not revoke an old Apple certificate before the new one works, because revoking it invalidates every profile that uses it.

## Troubleshooting {#troubleshooting}

### No Profile Matching the App {#no-matching-profile}

If the iOS build fails with an error like `No profile for team ... matching ... found` or `doesn't support the ... capability`, the provisioning profile does not match your app. Check that the profile's App ID is your app identifier, that it is an **App Store Connect** profile, and that it uses the certificate in `IOS_DISTRIBUTION_CERT_P12_BASE64`. If you enabled a capability such as push notifications in Native Mobile Builder, enable it for the App ID too, then edit and download the profile again.

### Version Code Already Used {#version-code-used}

If Google Play reports that a version code was already used, the workflow could not read the version codes in use. Check that `GOOGLE_PLAY_JSON_KEY` is set and that the service account has access to the app in Play Console. Google Play also does not accept a version code that an earlier upload used, even if that upload was never released. In that case, raise the build number in Native Mobile Builder above the highest version code you ever uploaded.

### Upload Only Allowed as Draft {#draft-app}

If Google Play reports `Only releases with status draft may be created on draft app`, the app is not yet published on any track. Publish the first release in Play Console first, as described in the [Prerequisites](#prerequisites).

### Branch Not Allowed to Deploy {#branch-not-allowed}

If you protect store uploads and a job fails with `Branch "BRANCH_NAME" is not allowed to deploy to store due to environment protection rules`, you started the upload from another branch than `master`. Run the workflow from `master`.

### Xcode Not Installed {#xcode-not-installed}

If the **Select Xcode** step fails, the runner image does not include the version in `XCODE_VERSION`. The error lists the installed versions. Set `XCODE_VERSION` to one of them that your native template supports.

### Signing Certificate Without Private Key {#missing-private-key}

If the iOS build cannot find a signing identity, the *.p12* file probably does not contain the private key. Export the certificate again on the Mac that created the certificate request, from **My Certificates** in Keychain Access.

## Read More

* [Native Template](/refguide/mobile/distributing-mobile-apps/building-native-apps/native-template/)
* [Build a Mendix Native App with Bitrise](/refguide/mobile/distributing-mobile-apps/building-native-apps/bitrise/)
* [fastlane documentation](https://docs.fastlane.tools/)
* [Play Console Help: Set up an open, closed, or internal test](https://support.google.com/googleplay/android-developer/answer/9845334)
* [TestFlight overview](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/)
