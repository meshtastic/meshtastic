---
title: Testing
sidebar_position: 7
last_updated: 2026-12-23
description: Testing strategy for the Meshtastic KMP project — test categories, commands, what is not on the Toolchain yet, and CI integration.
parent: Developer Guide
---

# Testing

Testing strategy and practices for the Meshtastic KMP project.

## Test categories

### KMP unit tests (`test`)

Shared tests written once and run on the JVM and as Android host tests. `test` also compiles for iOS, but iOS test execution is disabled, so no iOS test runs. Modules that target `wasmJs` also run it in headless Chrome:

```shell
./kotlin test -p jvm
./kotlin test -p android
# the web target
./kotlin test -p wasmJs
```

- Business logic tests
- Data model validation
- Search/ranking algorithm tests
- Route serialization tests

### Android host tests

Android-specific tests that run on the JVM, in `test@android` or in the Android apps' `test` directories (`apps/android-foss/test`, `apps/android-google/test`):

```shell
./kotlin test -p android
./kotlin test -m android-foss -p android
```

- ViewModel tests
- Repository tests with Room fakes
- Android-specific integration tests

The Toolchain gives these no AGP-merged resources and no libraries' `R` classes, so a test that needs Android resources fails.

### Compose UI tests

Compose Multiplatform UI test framework:

```kotlin
@Test
fun myScreenTest() = runComposeUiTest {
    setContent { MyScreen() }
    onNodeWithText("Expected").assertIsDisplayed()
}
```

Located in `test` or `test@jvm`.

### Screenshot tests, store screenshots and baseline profiles

`./kotlin test -m screenshot-tests` renders each shared preview on the Compose Desktop test host and compares it with a golden under `screenshot-tests/goldens/`. The renders use bundled Roboto and Roboto Mono (`screenshot-tests/testResources/fonts`), a pinned clock and UTC, so the goldens are the same on every host (CJK and emoji text falls back to the system's `fonts-noto-cjk` and `fonts-noto-color-emoji`, which a recording host needs); they are compared on Linux only (CI compares them in the `test` job's `./kotlin test -p jvm`, on Linux), and other hosts skip the compare unless `SCREENSHOTS_ANY_OS=1`. Re-record on Linux with `SCREENSHOTS_RECORD=1 ./kotlin test -m screenshot-tests`, then refresh the doc-image copies in `docs/assets/screenshots/` in a second run, `SCREENSHOTS_EXPORT_DOCS=1 ./kotlin test -m screenshot-tests --include-classes='*ExportDocsScreenshotsTest'`.

`store-screenshots.yml` captures the store screenshots from the real debug apps on emulators (`store-screenshots/capture-android.sh`). `scheduled-baseline.yml` regenerates the baseline profile both release APKs ship, `androidApp/src/main/generated/baselineProfiles/baseline-prof.txt`, daily: `scripts/baseline-profile.sh` cold-starts an unobfuscated release build on an API 34 emulator and dumps the profile ART recorded, then the workflow opens a PR when it changed. `docs/assets/screenshots/README.md` describes the screenshot layout.

### SDK session tests

`core:data`'s JVM tests drive the [meshtastic-sdk](https://github.com/meshtastic/meshtastic-sdk) session the app runs on every link. They replay the two-stage PhoneAPI handshake and use a loopback TCP peer to check the session stream, the Room snapshot, the NodeDB refresh and stale-session rejection. `SdkTcpRoomTest` can run its snapshot test against a real radio: set `MESHTASTIC_SDK_TCP_HOST` (and `MESHTASTIC_SDK_TCP_PORT`, 4403 by default) and run `./kotlin test -m data -p jvm --include-classes='*SdkTcpRoomTest'`.

To build against unreleased SDK code, dispatch the SDK's [`snapshot.yml`](https://github.com/meshtastic/meshtastic-sdk/blob/main/.github/workflows/snapshot.yml) on its branch and set `meshtastic-sdk` in `gradle/libs.versions.toml` to the `-SNAPSHOT` version it publishes; Central's snapshot repository must be declared under `repositories:` in `project.yaml`.

## Test organization

```text
feature/my-feature/
├── test/org/meshtastic/feature/myfeature/
│   ├── MyBusinessLogicTest.kt
│   └── MyModelTest.kt
└── test@jvm/org/meshtastic/feature/myfeature/
    └── MyDesktopSpecificTest.kt
```

## Testing guidelines

### DO

- Write tests in `test` when possible (runs on the JVM and as an Android host test)
- Test business logic independently from UI
- Use fakes/stubs instead of mocks where practical
- Test edge cases: empty states, error states, boundary values
- Test deep link routing in `DeepLinkRouterTest`
- Keep tests fast — no network, no disk I/O in unit tests

### DON'T

- Don't test framework behavior (Compose internals, Room queries)
- Don't create tests that depend on other feature modules
- Don't use `Thread.sleep` — use coroutine test dispatchers
- Don't rely on test execution order

## Running tests

```shell
# All tests
./kotlin test -p jvm -p android

# Specific module
./kotlin test -m docs -p jvm

# Code quality
./kotlin check detekt lint

# Full verification
./kotlin do lintFormat
./kotlin check detekt lint
./kotlin build -p jvm -p android -p iosSimulatorArm64
./kotlin test -p jvm -p android
```

## CI integration

Tests run automatically on:
- Pull requests whose changes match the `android`, `desktop` or `web` path filter (`pull-request.yml`)
- The merge queue (`merge-queue.yml`)
- Pushes to `main` (`main-check.yml`)

Each of these calls `reusable-check.yml`, whose `test` and `android` jobs run `./kotlin test` for jvm and android. CI fails on Kotlin compiler warnings, so fix any your change adds.

The web target's jobs are in `reusable-check.yml` too: `web-check` builds and smoke-tests the web app and runs most wasmJs tests, and `web-tests` runs the core modules' wasmJs tests. A pull request runs both when its changes match the `web` path filter, `main` runs both, and the merge queue runs `web-tests` only.

Single-runner jobs in `reusable-check.yml` run on the pinned Ubuntu LTS x64 label with the Toolchain's caches. One job uses a matrix: `build-desktop` runs across macOS, Windows and Linux x64 and arm64, on the labels its own matrix lists. Flatpak verification is its own workflow, `verify-flatpak.yml`, which is not ported to the Toolchain and fails by design. The pinned Ubuntu LTS arm label and the container-backed `ubuntu-slim` runners carry the lightweight jobs. `.skills/testing-ci/SKILL.md` has the four-tier rule.
