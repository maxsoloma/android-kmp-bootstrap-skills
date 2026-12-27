# Stack review — 2026-12-27

The 3.6.0 update preserves Kotlin Toolchain as the sole backend and moves every pin
to the latest stable release.

| Component | Pin / decision |
|---|---|
| Kotlin Toolchain | Updated 0.13.0 → 0.15.0, published release wrappers |
| Kotlin / Compose Multiplatform | 2.5.0 / 1.13.0 |
| Material 3 / Activity Compose | 1.13.0 / 1.13.1 |
| Navigation 3 | 1.2.0, already latest stable |
| Serialization | 1.13.0, including the generator |
| Koin / Ktor | 4.2.2 / 3.6.3 |
| Coroutines / Settings | 1.11.0 / 1.3.0, already latest stable |
| Lifecycle | 2.11.1 |
| JUnit | 4.13.2, already latest stable |
| Android SDK min / target / compile | 26 / 37 / 37 (rendered as 37.2); accepted minimum 24 |
| Firebase Android | Analytics 24.0.0, Messaging 26.0.3, Config 24.0.2; BoM 35.3.0 alignment |
| Firebase Apple | 13.3.0, exact SPM products |
| Koin agent skills | Updated 2.0.0 → 2.0.3 |
| GitHub Actions | checkout v7 and setup-java v6 already current; upload-artifact v7 |

Compose Multiplatform 1.13.0 requires Android minimum SDK 24 and compile SDK 37.1.
A spike with Koin, Navigation 3, Ktor and Settings on four targets (iOS deployment
target 15.0) and compile SDK 37.1 built and tested with exit 0 for Android, JVM,
Wasm JS and the iOS simulator. The same project with compile SDK 37 failed the
Android AAR metadata check. Toolchain 0.15.0's own default compile SDK is 37.2 (KTC-6197);
the recipes pin the same 37.2, which also built and passed the Android tests. Toolchain 0.15.0 warns that
`settings.kotlin.serialization.format` is deprecated. The bundled upstream
wrappers are byte-identical to the published 0.15.0 artifacts.

## Failures observed on macOS

- Baseline `./kotlin test`: 91 of 92 tests passed;
  `installedOrchestratorRunsOutsideRepository` failed with `NoSuchFileException`
  for the JDK's `lib/ct.sym`.
- Cause: Toolchain 0.13.0 writes `extract.cache` flag format 4 and 0.15.0 writes 5.
  Each deletes and re-extracts the shared JDK when it sees the other's flag. An
  isolated shared-cache experiment reproduced the re-extraction in both
  directions. At the failure, another session's 0.15.0 process had started one
  second before the JDK directory was recreated. Run side by side in an isolated home, the
  3.5.0 launcher crashed in 3 of 3 rounds (one `SIGABRT`) while the 0.15.0 launcher
  succeeded; two 0.15.0 launchers succeeded in all 6 runs. Mixing versions that use
  the same JDK remains an upstream limitation.
- The macOS CI job for tag `v3.5.0` failed with 78 HTTP 429 responses from Maven
  Central while the same commit passed on `main`, so it was transient. Toolchain
  0.14.0 optimizes checksum downloading (KTC-6082); that is a possible mitigation,
  not a proven fix.
- Local crash reports from Homebrew Git (after fork) and simulator daemon SIGTERM
  timeouts do not originate in this repository and are not addressed.

The current AGP 9 migration separates Android app entry points from KMP shared
libraries and uses `com.android.kotlin.multiplatform.library` in Gradle projects.
This generator already separates `androidApp` from the `shared` library. Toolchain
owns its Android tooling; generated projects keep `project.yaml`, `module.yaml`,
`src` and `src@platform`. No Gradle backend or legacy-API escape hatch was added.

## Firebase and agent behavior

The generator implements native mobile Analytics, Messaging and Remote Config.
Android uses official resource names instead of a Google Services Gradle plugin;
Apple uses SPM and a bundled plist. Config validation binds project ID, numeric
project/sender IDs and application/bundle ID. Public SDK config is embedded in
the normalized spec for path-independent replay. Missing files remain explicit
CONFIG_MISSING, SDK identity validation is CONFIGURED, live checks start NOT_RUN.

Messaging uses current FID registration APIs on both platforms, notification
permission actions, Android foreground notifications and explicit SwiftUI
delegate/APNs mapping. Firebase delegate swizzling is disabled for SwiftUI hosts,
with manual notification Analytics forwarding. Backend registration, Apple
signing/APNs credentials, Analytics account linking and live receipts remain
application/account work.

Crashlytics is rejected because its build ID/mapping and dSYM upload tooling is
not implemented. Auth/Firestore/Storage and desktop/Wasm Firebase are not recipes.

The portable skill and generated AGENTS.md describe fresh-context workers,
bounded briefs, file ownership, concise evidence and serial device ownership.
In the 3.1.0 review, two independent fresh-context reviews checked wizard behavior
and Firebase code;
the dependency name, sender consistency and SwiftUI delegate findings were fixed.

## Verification

3.6.0 results:

- `./kotlin do bundle` and `./kotlin test`: 96 tests passed, no skips.
- `claude plugin validate --strict`: passed.
- `scripts/verify-firebase.sh`: Android, shared Compose and SwiftUI recipes passed;
  the shared recipe also passed with iOS deployment target 15.0.
- `scripts/verify-platform-subsets.sh`: desktop, web, iOS Compose, iOS SwiftUI and
  Android KMP passed.
- Minimum SDK: a real Android build fails manifest merging with 23 and passes with 24.
- 3.6.0 `verify` over a 3.5.0 project pinned to 0.13.0: desktop and Android passed.
- 48-stack matrix: 48 of 48 passed (16 each for Android, shared Compose and SwiftUI)
  in CI run 52114435709 on commit 535d2d4. The same run passed the platform-only
  projects and Firebase recipes. Later commits in this release change only this file.
- The four-target recipe (Android, iOS, desktop, web) was built locally through the
  shared Firebase recipe and in CI through the shared matrix group.
- Not separately validated: the Codex plugin manifest. Only its version alignment is
  tested; no strict Codex validator was run.

Results recorded for 3.1.0 and earlier apply to their own pins and are not
evidence for this update. No cloud project/app is created and no live Firebase
receipt, signed device push, production release or marketplace publication is
claimed.

## Sources

- [Kotlin releases](https://kotlinlang.org/docs/releases.html)
- [Toolchain 0.15.0](https://github.com/JetBrains/kotlin-toolchain/releases/tag/v0.15.0)
- [Compose 1.13](https://kotlinlang.org/docs/multiplatform/whats-new-compose-113.html)
- [Navigation 3 setup](https://kotlinlang.org/docs/multiplatform/compose-navigation-3.html)
- [Navigation 3 published versions](https://repo1.maven.org/maven2/org/jetbrains/androidx/navigation3/navigation3-ui/maven-metadata.xml)
- [Serialization published versions](https://repo1.maven.org/maven2/org/jetbrains/kotlinx/kotlinx-serialization-json/maven-metadata.xml)
- [Koin agent skills 2.0.3](https://github.com/InsertKoinIO/koin-skills/tree/v2.0.3)
- [KMP AGP 9 migration](https://kotlinlang.org/docs/multiplatform/multiplatform-project-agp-9-migration.html)
- [Firebase Android releases](https://firebase.google.com/support/release-notes/android)
- [Firebase Apple releases](https://firebase.google.com/support/release-notes/ios)
- [Android FCM setup](https://firebase.google.com/docs/cloud-messaging/android/get-started)
- [Apple FCM setup](https://firebase.google.com/docs/cloud-messaging/ios/get-started)
- [Firebase SwiftUI integration](https://firebase.google.com/docs/ios/learn-more#swiftui)
