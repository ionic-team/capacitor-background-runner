# Change Log

## [4.1.0](https://github.com/ionic-team/capacitor-background-runner/compare/4.0.0...4.1.0) (2026-11-30)


### Features

* upgrade to Capacitor 9 GA ([#192](https://github.com/ionic-team/capacitor-background-runner/issues/192)) ([f0a2cf2](https://github.com/ionic-team/capacitor-background-runner/commit/f0a2cf286b6c1271b636eea65ee49a8ac672d96d))


### Bug Fixes

* **iOS:** scheduled at in the past ([#189](https://github.com/ionic-team/capacitor-background-runner/issues/189)) ([1fb9b5e](https://github.com/ionic-team/capacitor-background-runner/commit/1fb9b5ef10946d47697d6659ca0e279187738737))

## [4.0.0](https://github.com/ionic-team/capacitor-background-runner/compare/3.1.0...4.0.0) (2026-10-30)


### ⚠ BREAKING CHANGES

* **android:** allow offline background execution ([#159](https://github.com/ionic-team/capacitor-background-runner/issues/159))
* align plugin baselines with core ([#162](https://github.com/ionic-team/capacitor-background-runner/issues/162))
* **local-notifications:** plugin now uses local-notifications plugin configuration for smallIcon and sound

### Features

* align plugin baselines with core ([#162](https://github.com/ionic-team/capacitor-background-runner/issues/162)) ([f54a32c](https://github.com/ionic-team/capacitor-background-runner/commit/f54a32c0fb163df5dde17673e13817298b47d32a))


### Bug Fixes

* **android:** allow offline background execution ([#159](https://github.com/ionic-team/capacitor-background-runner/issues/159)) ([a0c6556](https://github.com/ionic-team/capacitor-background-runner/commit/a0c6556222b804962fa5670de938276679f92a99))
* **android:** keep JS engine classes from R8 ([5b267eb](https://github.com/ionic-team/capacitor-background-runner/commit/5b267eb04c4bf31283253b55685feff4c2bbfa4e))
* **android:** making install_libs script more robust ([#172](https://github.com/ionic-team/capacitor-background-runner/issues/172)) ([a382cf2](https://github.com/ionic-team/capacitor-background-runner/commit/a382cf23f0ef0a71c39ae5f9a5e5ed53aa983b1b))
* **android:** Pass channelId to Notification ([#175](https://github.com/ionic-team/capacitor-background-runner/issues/175)) ([#176](https://github.com/ionic-team/capacitor-background-runner/issues/176)) ([b0f3a65](https://github.com/ionic-team/capacitor-background-runner/commit/b0f3a65247f0f263259657e2b479c439c749fffc))
* **android:** resolve the JS engine AAR without a postinstall script ([#177](https://github.com/ionic-team/capacitor-background-runner/issues/177)) ([3b7c73d](https://github.com/ionic-team/capacitor-background-runner/commit/3b7c73d68b2430ed24e48a423bc35f2a4d65883d))
* **ios:** remove usage of APIs deprecated in iOS 14 and iOS 15 ([6b73444](https://github.com/ionic-team/capacitor-background-runner/commit/6b734447c459a5d76a00d1f0140fcc6e971165f6))
* **ios:** resolve requestPermissions for geolocation once the user answers ([#183](https://github.com/ionic-team/capacitor-background-runner/issues/183)) ([7d5f204](https://github.com/ionic-team/capacitor-background-runner/commit/7d5f204e61a3e20612e444b37cb9f6753131d899))
* **local-notifications:** read config from LocalNotifications plugin object ([#170](https://github.com/ionic-team/capacitor-background-runner/issues/170)) ([be5a78e](https://github.com/ionic-team/capacitor-background-runner/commit/be5a78ec232b1389ec17d090f3ef7bd3311dcb44))

## 3.1.0

### Minor Changes

- 05fc2ac: (Android): Replaces the default proguard file proguard-android.txt with proguard-android-optimize.txt which allows proguard optimizations

## 3.0.0

### Major Changes

- f04d668: Support for Capacitor 8. The Android Min SDK is now 24 and iOS deployment target is 15.

## 2.3.0

### Minor Changes

- 2579bcc: iOS: Adding support for Swift Package Manager
- 55d5b7e: Fixes an issue where CapacitorBackgroundRunner overwrites the UNUserNotificationCenter.current().delegate, causing conflicts with other plugins that rely on notification handling

## 2.2.0

### Minor Changes

- 2eda1d1: Fixes an issue where Android Notification small icons were always using the default icon
- b76dbd4: (Android): Updating QuickJS to latest (2025-04-26)
- a484f9f: Adding handling for Android notifications
- ef998c1: Adding support for 16kb page sizes on Android
- 8ef1ca0: Fixes a crash when setting badge on iOS

## 2.1.0

### Minor Changes

- 0e13e79: Adding support to Capacitor 7

## 2.0.0

### Major Changes

- 4cc44dd: Adding a new App API, as well as app badge manipulation methods to the Notifications API
- 36d9a61: Fixing typo in CapacitorWatch interface name
- 3194a7d: Updates to support Capacitor 6

### Minor Changes

- 7adb608: (Android) Adding support for Content-Length in fetch requests
- 4957271: (iOS) Fixing task repeat functionality

## 1.1.0

### Minor Changes

- 142e96d: (iOS) KV: calling `get` on an non-existent key returns null instead of empty object
  (iOS) Fixed an issue within Runner that could potentially cause EXC_BAD_ACCESS crashes
- 18f72b6: More reliability fixes for the JS Engine used in the Background Runner:
  - (Android) Fixes in runtime during background execution
  - (Android) Improvements in native lib handling for testing

  When updating, if you have an existing Android app, be sure to delete the `android-js-engine-release.aar` from `android/src/main/libs`, and add the following to `android/app/build.gradle`:

  ```diff
  ...

  repositories {
      flatDir{
          dirs '../capacitor-cordova-android-plugins/src/main/libs', 'libs'
  +		dirs '../../node_modules/@capacitor/background-runner/android/src/main/libs', 'libs'
      }
  }
  ...

  ```

- d6511b2: (Android): Fixing issue that disabled `appStateChange` events
- b09f30e: Reliability fixes for the JS Engine used in the Background Runner:
  - (Android) Improvements to QuickJS integration
  - (Android / iOS) Improvements in the handling of multiple dispatched events

### Patch Changes

- 174f2fe: Fixing incorrect method name in CapacitorGeolocation
- 11124d2: (iOS): Removing unnecessary run loop thread causing spike in CPU while the app was in the foreground

## [1.0.5](https://github.com/ionic-team/capacitor-background-runner/compare/1.0.4...1.0.5) (2023-08-17)

### Bug Fixes

- using fully qualitifed class name for TimedNotificationPublisher ([c4b3bd8](https://github.com/ionic-team/capacitor-background-runner/commit/c4b3bd8c9f4fb881bfab05b2c95c2e0d7387cee8))

## [1.0.4](https://github.com/ionic-team/capacitor-background-runner/compare/1.0.3...1.0.4) (2023-08-10)

**Note:** Version bump only for package @capacitor/background-runner

## [1.0.3](https://github.com/ionic-team/capacitor-background-runner/compare/1.0.2...1.0.3) (2023-08-10)

**Note:** Version bump only for package @capacitor/background-runner

## [1.0.2](https://github.com/ionic-team/capacitor-background-runner/compare/1.0.1...1.0.2) (2023-08-10)

**Note:** Version bump only for package @capacitor/background-runner

## [1.0.1](https://github.com/ionic-team/capacitor-background-runner/compare/1.0.0...1.0.1) (2023-08-09)

### Bug Fixes

- setting JavaVersion to 17 ([#14](https://github.com/ionic-team/capacitor-background-runner/issues/14)) ([5844d0c](https://github.com/ionic-team/capacitor-background-runner/commit/5844d0c814378b9c4ebafe752c297d7110e8c2ba))
- Supporting post install script on Windows ([#12](https://github.com/ionic-team/capacitor-background-runner/issues/12)) ([75b4ed0](https://github.com/ionic-team/capacitor-background-runner/commit/75b4ed0cdb44c4caa506c9969b7fdbbe2e122779))
- Updating to Gradle 8 ([#17](https://github.com/ionic-team/capacitor-background-runner/issues/17)) ([353dbe3](https://github.com/ionic-team/capacitor-background-runner/commit/353dbe331f5ed2344ded407041e001e440b9d0ee))

# 1.0.0 (2023-07-18)

### Features

- Android JS Engine / Plugin ([#6](https://github.com/ionic-team/capacitor-background-runner/issues/6)) ([1f52918](https://github.com/ionic-team/capacitor-background-runner/commit/1f52918784d91558a3e7798d5449887d7fb5cd32))
- Capacitor Plugin ([#3](https://github.com/ionic-team/capacitor-background-runner/issues/3)) ([ffac505](https://github.com/ionic-team/capacitor-background-runner/commit/ffac505560c144d2478ed6de49dc7d0c5130b15c))
- **iOS:** Adding Capacitor Web APIs ([#4](https://github.com/ionic-team/capacitor-background-runner/issues/4)) ([7daa335](https://github.com/ionic-team/capacitor-background-runner/commit/7daa3350335989e8caf20c7258074a6dfa5d2cfe))

# 1.0.0-rc.1 (2023-07-18)

### Features

- Android JS Engine / Plugin ([#6](https://ionic.io/issues/6)) ([1f52918](https://ionic.io/commits/1f52918784d91558a3e7798d5449887d7fb5cd32))
- Capacitor Plugin ([#3](https://ionic.io/issues/3)) ([ffac505](https://ionic.io/commits/ffac505560c144d2478ed6de49dc7d0c5130b15c))
- **iOS:** Adding Capacitor Web APIs ([#4](https://ionic.io/issues/4)) ([7daa335](https://ionic.io/commits/7daa3350335989e8caf20c7258074a6dfa5d2cfe))
