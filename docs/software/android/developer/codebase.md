---
title: Codebase
sidebar_position: 2
last_updated: 2026-12-15
description: Repository layout, package namespacing, and the Kotlin Toolchain build — module files, templates, the two Android apps, and key commands.
parent: Developer Guide
---

# Codebase

Repository layout, namespacing conventions, and build system overview.

## Repository Structure

```text
Meshtastic-Android/
├── androidApp/             # Android sources both apps share (src/main, linked into each app)
├── apps/
│   ├── android-google/     # Google Play app (proprietary Google integrations — Gemini, Maps, Play services)
│   └── android-foss/       # the app without Google services
├── desktopApp/             # Desktop JVM application
├── webApp/                 # Kotlin/Wasm browser application (webApp/README.md)
├── appShell/               # The main screen and navigation graph every host shows
├── feature/                # Feature modules (KMP, except widget and xr)
│   ├── intro/
│   ├── messaging/
│   ├── connections/
│   ├── map/
│   ├── map-maplibre/
│   ├── map-terrain/
│   ├── coverage/
│   ├── node/
│   ├── settings/
│   ├── firmware/
│   ├── docs/
│   ├── wifi-provision/
│   ├── widget/             # Android sources linked into both apps (no module.yaml)
│   ├── xr/                 # Android only (platforms: [android])
│   └── discovery/
├── core/                   # Core infrastructure modules (KMP, except the barcode modules and nfc)
│   ├── barcode/            # Android only: the QR scanner dialog
│   ├── barcode-mlkit/      # Android only: the google app's QR decoder
│   ├── barcode-zxing/      # Android only: the foss app's QR decoder
│   ├── ble/
│   ├── cinema-catalog/     # XR cinema room manifest and downloads (jvm, android)
│   ├── common/
│   ├── data/
│   ├── database/
│   ├── datastore/
│   ├── di/
│   ├── domain/
│   ├── konsist/
│   ├── model/
│   ├── navigation/
│   ├── network/
│   ├── nfc/                # Android only
│   ├── prefs/
│   ├── repository/
│   ├── resources/
│   ├── service/
│   ├── takserver/
│   ├── testing/
│   └── ui/
├── schema-strings/         # JVM generator for schema_strings.xml from the protobufs field metadata
├── plugins/                # Local Toolchain plugins (build config, locales, detekt, lint)
├── project.yaml            # The module list and plugin list
├── *.module-template.yaml  # Shared module settings (kmp-library, kmp-compose, kmp-feature, metro, room, ...)
├── kotlin                  # The Kotlin Toolchain wrapper (./kotlin)
├── docs/                   # Documentation source (markdown)
│   └── en/                 # English source; other locales live under docs/<locale>/user/
│       ├── user/
│       └── developer/
├── gradle/                 # The version catalog only
│   └── libs.versions.toml
└── .github/workflows/      # CI/CD workflows
```

## Namespacing Convention

All Kotlin packages follow the pattern:
```text
org.meshtastic.{layer}.{module}.{subpackage}
```

Examples:
- `org.meshtastic.core.navigation` — core navigation module
- `org.meshtastic.feature.docs.ui` — docs feature UI package
- `org.meshtastic.app.di` — app DI configuration

## Build System

### Kotlin Toolchain

The build is the JetBrains Kotlin Toolchain, run through `./kotlin`; there are no Gradle build scripts. Configuration:

- **Modules:** `project.yaml` lists them; each has a `module.yaml`
- **Shared settings:** the `*.module-template.yaml` files at the root, applied under `apply:` in a `module.yaml`
- **Version catalog:** `gradle/libs.versions.toml`, read in a module file as `$libs.<alias>`
- **Local plugins:** `plugins/`, listed under `plugins:` in `project.yaml`
- **Source trees:** `src` and `test` are common; `src@<platform>` and `test@<platform>` hold one platform's code; aliases such as `src@nonWeb`, `src@jvmAndroid` and `src@nonAndroid` are declared under `aliases:` in a module's `module.yaml`

### Module Templates

| Template | Purpose |
|--------|---------|
| `kmp-feature.module-template.yaml` | Feature module setup: applies `kmp-library`, `kmp-compose` and `metro`, and adds the Compose, Navigation 3, Lifecycle and `metrox-viewmodel-compose` dependencies every feature needs |
| `kmp-library.module-template.yaml` | Shared KMP library module (jvm, android, iosSimulatorArm64 and wasmJs) |
| `kmp-compose.module-template.yaml` | KMP library that also ships Compose UI |
| `metro.module-template.yaml` | Metro compiler plugin (`dev.zacsweers.metro.compiler`) |
| `room.module-template.yaml` | Room KMP setup (KSP) |
| `code-quality.module-template.yaml` | The detekt and lint plugins and their settings |
| `android-app.module-template.yaml` | Settings and dependencies both Android apps share |

### Build Variants (Android)

| App | Description |
|--------|-------------|
| `apps/android-google` | Google Play distribution; includes proprietary APIs |
| `apps/android-foss` | The app without Google services; FOSS-only dependencies |

Each is an `android/app` module with its own flavor code, res and manifest overlay. The shared `androidApp/src/main` sources and `feature/widget` are linked into both by `scripts/spike-gen-android-apps.py`; run it with `--check` to see whether a generated file is stale.

### Key Commands

```shell
# Compile every module for the JVM and Android, then for iOS
./kotlin build -p jvm -p android
./kotlin build -p iosSimulatorArm64

# Run tests (add -m <module> to pick one)
./kotlin test -p jvm -p android

# Code quality: format, then the detekt and lint gates
./kotlin do lintFormat
./kotlin check detekt lint

# Android apps
./kotlin build -m android-google -m android-foss

# Desktop run
./kotlin run -m desktopApp

# Desktop executable jar
./kotlin package -m desktopApp -f executable-jar
```

`scripts/package-desktop.sh` wraps that jar in the host OS's native installers (DMG on macOS, MSI and EXE on Windows, DEB, RPM and AppImage on Linux), as `release.yml` does. Dokka is not wired to the Toolchain yet.

## Version Catalog Highlights

Key dependencies in `gradle/libs.versions.toml`:

| Category | Library |
|----------|---------|
| Compose | Compose Multiplatform (JetBrains) |
| Navigation | Navigation 3 |
| DI | Metro (`AppScope` aggregation) |
| Serialization | kotlinx.serialization |
| Database | Room KMP |
| Networking | Ktor |
| Markdown | multiplatform-markdown-renderer |
| BLE | Kable |
| Serial | usb-serial-for-android (Android), jSerialComm (Desktop) |
| Testing | kotlin-test, Kotest, Turbine, Compose Multiplatform UI test |
