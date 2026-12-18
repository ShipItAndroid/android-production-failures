# Android production failures, reproduced

An index of the failures covered by [Ship It Android](https://www.youtube.com/@ShipItAndroid). Each entry has a symptom you can search for, a video that explains the cause and the fix, and a public repo that reproduces the break and the fix on an emulator.

Hit something in production that tutorials skip? [Send it in](https://github.com/ShipItAndroid/android-production-failures/issues/new/choose). Strong cases become videos, with credit if you want it.

## Release-only crashes

| Symptom | Video | Repro |
| --- | --- | --- |
| `NoSuchMethodException` or a missing constructor in release, debug works (R8 full mode, AGP 8+) | [NoSuchMethodException in Release Only? Blame R8 Full Mode](https://youtu.be/YnBirAr9SyY) | [shipit-r8-full-mode-reflection](https://github.com/ShipItAndroid/shipit-r8-full-mode-reflection) |
| JNI local reference leaks, `FindClass` failing on a native thread, calls with an exception pending, Modified UTF-8 strings | [JNI Bugs CheckJNI Catches That Your Release Build Won't](https://youtu.be/09HHEdjRvVI) | [shipit-jni-mistakes](https://github.com/ShipItAndroid/shipit-jni-mistakes) |

## Breaks when you raise targetSdk

| Symptom | Video | Repro |
| --- | --- | --- |
| targetSdk 37: local TCP connects time out instead of failing fast; UDP fails with `EPERM` | [targetSdk 37 Turns Local TCP Calls Into Timeouts](https://youtu.be/-kPsfl3kbhc) | [shipit-android17-local-network](https://github.com/ShipItAndroid/shipit-android17-local-network) |
| API 37: `screenOrientation`, `resizeableActivity` and aspect-ratio limits ignored on tablets | [screenOrientation=portrait Is Ignored on Tablets at API 37](https://youtu.be/6ZJ0e55HpwU) | [shipit-android17-portrait-only](https://github.com/ShipItAndroid/shipit-android17-portrait-only) |

## Slow Gradle builds

| Symptom | Video | Repro |
| --- | --- | --- |
| A no-edit rebuild still reruns Kotlin compile, dex and packaging (`Instant.now()` in a `ValueSource`) | [Nothing Changed, Gradle Recompiled Anyway: Instant.now()](https://youtu.be/ehXurW9vM5A) | [shipit-gradle-build-speed](https://github.com/ShipItAndroid/shipit-gradle-build-speed) |

## Lost user data

| Symptom | Video | Repro |
| --- | --- | --- |
| Process death (Home, then `am kill`): the form comes back empty, quantity and step reset, while rotation keeps everything (state held only in the ViewModel) | [ViewModel Dies in Process Death. Saved State Doesn't](https://youtu.be/BX1-UqI7vJQ) | [shipit-process-death-saved-state](https://github.com/ShipItAndroid/shipit-process-death-saved-state) |
| Offline sync: offline adds vanish, stale copies overwrite newer edits, retries create duplicates | [Last Write Wins Drops Older Edits: Offline-First Interview](https://youtu.be/WQBzz5pjlmc) | [shipit-offline-first-sync-interview](https://github.com/ShipItAndroid/shipit-offline-first-sync-interview) |
| App opens normally after an update but the saved data is gone, with no crash and no dialog: `fallbackToDestructiveMigration` dropped and recreated the tables because the Room migration was missing | [fallbackToDestructiveMigration Deletes Your Users' Data](https://youtu.be/RH1Af0QBhW4) | [shipit-room-destructive-migration](https://github.com/ShipItAndroid/shipit-room-destructive-migration) |

## Jank and ANRs

| Symptom | Video | Repro |
| --- | --- | --- |
| ANR trace shows the main thread in `nativePollOnce` or waiting on a lock; the real culprit is another thread holding that lock (follow `held by thread N`) | [nativePollOnce Usually Means the ANR Culprit Is Elsewhere](https://youtu.be/U-ULDZd8x2A) | [shipit-anr-trace-anatomy](https://github.com/ShipItAndroid/shipit-anr-trace-anatomy) |

## Work that outlives the screen

| Symptom | Video | Repro |
| --- | --- | --- |
| User presses Back, the ViewModel is cleared and viewModelScope cancelled, but the download keeps logging chunks: a blocking read, a GlobalScope launch or a NonCancellable block ignores cancellation | [viewModelScope Is Cancelled. Your Blocking Read Isn't.](https://youtu.be/y1PthvU3Inw) | [shipit-coroutine-cancellation-leak](https://github.com/ShipItAndroid/shipit-coroutine-cancellation-leak) |

## Accessibility gaps

| Symptom | Video | Repro |
| --- | --- | --- |
| An agent's `android input tap text=Checkout` exits 0 but taps the screen title: the icon-only Checkout button has no text or contentDescription, so neither the Android CLI nor TalkBack can find it | [Android CLI Tapped the Title, Not Your Checkout Button](https://youtu.be/5GZh-FOmPgU) | [shipit-android-cli](https://github.com/ShipItAndroid/shipit-android-cli) |

## Breaks after a library upgrade

| Symptom | Video | Repro |
| --- | --- | --- |
| After moving to Compose BOM 2026.11.01 (Compose 1.13), the keyboard opens and the focused field stays hidden, with no crash and no log error: `Modifier.onFocusedBoundsChanged` still compiles but no longer does anything. The build also fails until compileSdk is 37.1. | [onFocusedBoundsChanged Now Does Nothing in Compose 1.13](https://youtu.be/V4KhmYtAFes) | [shipit-compose-bom-2026-11](https://github.com/ShipItAndroid/shipit-compose-bom-2026-11) |

## KMP and native code

| Symptom | Video | Repro |
| --- | --- | --- |
| Shared KMP money math prints `$6.6000000000000005` and `$1.2E7` (`Double`, `String.format` is JVM-only) | [String.format Is JVM-Only. KMP Money Math Pays for It](https://youtu.be/1oEl0C8Bn0M) | [shipit-kmp-what-still-goes-wrong](https://github.com/ShipItAndroid/shipit-kmp-what-still-goes-wrong) |

## Distribution and Play policy

| Symptom | Video | Repro |
| --- | --- | --- |
| Lost signing key: developer verification won't let you register the app | [Lost Your Signing Key? Android Won't Let You Register](https://youtu.be/eOTTkLy8zlk) | [shipit-sideloading-january](https://github.com/ShipItAndroid/shipit-sideloading-january) |
| Play Protect blocks a zero-permission APK on Android 17 (not developer verification) | [Play Protect Blocked a Zero-Permission APK on Android 17](https://youtu.be/7O_mUSGNYwQ) | [shipit-sideloading-flow-24-hours](https://github.com/ShipItAndroid/shipit-sideloading-flow-24-hours) |

## On-device AI

| Symptom | Video | Repro |
| --- | --- | --- |
| AppFunctions (Android MCP): an omitted optional parameter arrives as null, 0, false or empty, not your Kotlin default | [AppFunctions Ignore Your Kotlin Default Parameters](https://youtu.be/dhFIPDtc9rs) | [shipit-android-appfunctions-mcp](https://github.com/ShipItAndroid/shipit-android-appfunctions-mcp) |

New entries are added as videos are published (Tuesdays and Fridays).
