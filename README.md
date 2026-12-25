# Talsec RASP RE Practice

Ten Android demo apps built from Talsec's public freeRASP and freeMalwareDetection
demo projects (https://github.com/talsec), handy for RASP testing and
reverse-engineering practice. They were built on 2026-12-14.

The APKs aren't stored in git (two of them are over GitHub's 100 MB file limit).
All ten are attached to the
[v1.0 release](https://github.com/FlyPhantomFly/Talsec_RASP_RE_Practice/releases/tag/v1.0).

All of them are signed with the standard Android debug key, so they install on a
device or emulator without any extra setup:

```sh
gh release download v1.0 -R FlyPhantomFly/Talsec_RASP_RE_Practice
adb install FreeRASP-Android_1.0_demo_debug.apk
```

## freeRASP

| APK | Upstream | Build | Package | Size |
|---|---|---|---|---|
| [`FreeRASP-Android_1.0_demo_debug.apk`](https://github.com/FlyPhantomFly/Talsec_RASP_RE_Practice/releases/download/v1.0/FreeRASP-Android_1.0_demo_debug.apk) | [Free-RASP-Android](https://github.com/talsec/Free-RASP-Android) | debug | `com.aheaditec.talsec.demoapp` | 74 MB |
| [`FreeRASP-Flutter_demo_debug.apk`](https://github.com/FlyPhantomFly/Talsec_RASP_RE_Practice/releases/download/v1.0/FreeRASP-Flutter_demo_debug.apk) | [Free-RASP-Flutter](https://github.com/talsec/Free-RASP-Flutter) | debug | `com.aheaditec.freerasp_example` | 190 MB |
| [`FreeRASP-ReactNative_demo_release.apk`](https://github.com/FlyPhantomFly/Talsec_RASP_RE_Practice/releases/download/v1.0/FreeRASP-ReactNative_demo_release.apk) | [Free-RASP-ReactNative](https://github.com/talsec/Free-RASP-ReactNative) | release | `com.freerasp.rn.example` | 110 MB |
| [`FreeRASP-KMP_demo_debug.apk`](https://github.com/FlyPhantomFly/Talsec_RASP_RE_Practice/releases/download/v1.0/FreeRASP-KMP_demo_debug.apk) | [Free-RASP-KMP](https://github.com/talsec/Free-RASP-KMP) | debug | `com.jetbrains.example` | 79 MB |
| [`FreeRASP-Capacitor_demo_debug.apk`](https://github.com/FlyPhantomFly/Talsec_RASP_RE_Practice/releases/download/v1.0/FreeRASP-Capacitor_demo_debug.apk) | [Free-RASP-Capacitor](https://github.com/talsec/Free-RASP-Capacitor) | debug | `io.ionic.starter` | 78 MB |
| [`FreeRASP-Cordova_demo_debug.apk`](https://github.com/FlyPhantomFly/Talsec_RASP_RE_Practice/releases/download/v1.0/FreeRASP-Cordova_demo_debug.apk) | [Free-RASP-Cordova](https://github.com/talsec/Free-RASP-Cordova) | debug | `io.ionic.starter` | 66 MB |

## freeMalwareDetection

| APK | Upstream | Build | Package | Size |
|---|---|---|---|---|
| [`freeMalwareDetection-Android_demo_debug.apk`](https://github.com/FlyPhantomFly/Talsec_RASP_RE_Practice/releases/download/v1.0/freeMalwareDetection-Android_demo_debug.apk) | [freeMalwareDetection-Android](https://github.com/talsec/freeMalwareDetection-Android) | debug | `com.talsec.freemalwaredetectiondemo` | 35 MB |
| [`freeMalwareDetection-Capacitor_demo_debug.apk`](https://github.com/FlyPhantomFly/Talsec_RASP_RE_Practice/releases/download/v1.0/freeMalwareDetection-Capacitor_demo_debug.apk) | [freeMalwareDetection-Capacitor](https://github.com/talsec/freeMalwareDetection-Capacitor) | debug | `io.ionic.starter` | 28 MB |
| [`freeMalwareDetection-ReactNative_demo_release.apk`](https://github.com/FlyPhantomFly/Talsec_RASP_RE_Practice/releases/download/v1.0/freeMalwareDetection-ReactNative_demo_release.apk) | [freeMalwareDetection-ReactNative](https://github.com/talsec/freeMalwareDetection-ReactNative) | release | `com.freemalwaredetection` | 82 MB |
| [`freeMalwareDetection-Cordova_demo_debug.apk`](https://github.com/FlyPhantomFly/Talsec_RASP_RE_Practice/releases/download/v1.0/freeMalwareDetection-Cordova_demo_debug.apk) | [freeMalwareDetection-Cordova](https://github.com/talsec/freeMalwareDetection-Cordova) | debug | `io.ionic.starter` | 28 MB |

The two React Native apps are release builds so their JS bundles ship inside the
APK; the rest are debug builds. All of them run standalone without a dev server.
The React Native release APKs were signed with `apksigner` after Gradle finished,
using the same debug keystore as the others.

## Building them yourself

These were built on Linux with JDK 21, the Android SDK (platform 37 for the newer
freeRASP demos, 34–36 for the rest), each project's Gradle wrapper (8.7 to 9.9.3),
Flutter 3.50.3, and Node 24.22.2 with npm 10.9.2.

```sh
# Android
cd Free-RASP-Android/FreeRASPDemoApp
./gradlew assembleDebug

# Flutter
cd Free-RASP-Flutter/example
flutter build apk --debug

# React Native (release build packs the JS bundle)
cd Free-RASP-ReactNative
yarn install
cd example
yarn install
cd android
./gradlew assembleRelease
# then sign the APK with ~/.android/debug.keystore (password: android)

# KMP
cd Free-RASP-KMP
./gradlew :example:composeApp:assembleDebug

# Capacitor (web build, sync, then Gradle)
cd Free-RASP-Capacitor/example
npm ci && CI=false npm run build
npx cap sync android
cd android
./gradlew assembleDebug

# Cordova (web build, add platform, then build)
cd Free-RASP-Cordova/example
npx ng build
npx cordova platform add android
npx cordova build android
```

The freeMalwareDetection demos follow the same pattern: plain Gradle under
`freeMalwareDetectionDemo/`, and repo-root apps for Capacitor, React Native and
Cordova.

A few things came up while building these (some may be fixed upstream by now):

- Make sure `javac` and `java` both come from JDK 21. If `javac` still points at
  JDK 8, Cordova derives `JAVA_HOME` from it, starts a JDK 8 Gradle daemon, and
  AGP 8.3+ fails with "No matching variant".
- `Free-RASP-Flutter/example` predates Flutter 3.50. It needed Gradle 9.9.3,
  AGP 9.5.3 and Kotlin 2.5.0 in `example/android/`, plus `-Xmx6g` in
  `org.gradle.jvmargs` after an OOM under parallel builds.
- For React Native, Metro resolves the plugin from the parent repo, so run
  `yarn install` in `Free-RASP-ReactNative/` as well as `example/`. Without it,
  `createBundleReleaseJsAndAssets` fails on `@babel/runtime`.
- Cordova builds need a system `gradle` on `PATH` (8.13 works), since Cordova
  generates its own wrapper per platform. They also need npm 10 rather than
  npm 11, which blocks install scripts project-wide (`EALLOWSCRIPTS`) and breaks
  the `npm install file:..` plugin fetch.
- In `Free-RASP-Cordova`, adding the local plugin with `file:..` can recurse
  (`ENAMETOOLONG`) because the plugin repo contains its own `example/` pointing
  back at the plugin. Installing from a copy with `example/`, `node_modules` and
  `.git` removed works.
- `freeMalwareDetection-Cordova` generates a project targeting Java 8 and
  Kotlin 1.7.10, which Gradle 8.7 rejects. Setting Java 17 and Kotlin 2.0.21 in
  `config.xml` fixes it (`AndroidJavaSourceCompatibility`,
  `AndroidJavaTargetCompatibility`, `AndroidKotlinJVMTarget` and
  `GradlePluginKotlinVersion` preferences).

## Not included

- `Free-RASP-Unity-POC` and `Free-RASP-UnrealEngine-POC` (need Unity / Unreal
  Engine to build)
- `Free-RASP-iOS` and `Free-RASP-ReactNative-SPM` (iOS only)
- `freeMalwareDetection-Flutter` (the repo has no example app)

## SHA-256

```text
25af1c9734ee3bfe2799c9270f54a40dfcba7f8091de2bcd6173829cdeef8064  FreeRASP-Android_1.0_demo_debug.apk
e3db29b5ee6f5897a3e8397b2820a68887ea1db4716d06fac7916b287524c79f  FreeRASP-Flutter_demo_debug.apk
c872f11011836613c61fddec0ca21bf29b8ac3368cae8bd358d74441ea24770b  FreeRASP-ReactNative_demo_release.apk
72b0a7a6b25353fad949bd0e19dd331d93fd49c43118461f6912316a7686ee9f  FreeRASP-KMP_demo_debug.apk
f66b58ed667192122cc0b76bcc3219af89ac5fca16834ec81725cface4a67a21  FreeRASP-Capacitor_demo_debug.apk
c0ecd8195ed5e7b2292c62a6464c509255ebf9ea38e91a5fdca367d2dedabb64  FreeRASP-Cordova_demo_debug.apk
88e35ac4be19f4d002f96cd81349784a71fee1ecd668e3edbb5659a1141d6bfe  freeMalwareDetection-Android_demo_debug.apk
4871ddf774f11e90a77eb334e3830ae3fe2fbb424cb0741e9449d3c8b1306abf  freeMalwareDetection-Capacitor_demo_debug.apk
206bd379e3f3d75bc843e6c3803345372b464604894c6419c43cd8a926bf98c5  freeMalwareDetection-ReactNative_demo_release.apk
b7c9092a64b7a5947894f7f06b2870634e911a49a46e9f6a0136e79b5b37a74a  freeMalwareDetection-Cordova_demo_debug.apk
```

## Community

<p align="center">
  <a href="https://t.me/+WeB9czfzI54zNWY5">
    <img src="https://img.shields.io/badge/Telegram-Reverse%20Engineering%20Discussion-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram: Reverse Engineering Discussion" />
  </a><br />
  <a href="https://t.me/Fly_Phantom_Fly">
    <img src="https://img.shields.io/badge/Telegram-%40Fly__Phantom__Fly-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram: @Fly_Phantom_Fly" />
  </a>
</p>

## License

The demo apps are Talsec's and are MIT licensed. See the upstream repositories
linked above for source and license text.
