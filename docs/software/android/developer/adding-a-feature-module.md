---
title: Adding a Feature Module
sidebar_position: 3
last_updated: 2026-12-15
description: Step-by-step guide for creating a new KMP feature module — module directory, module.yaml, DI, routes, navigation entries, and the checklist.
parent: Developer Guide
---

# Adding a Feature Module

Step-by-step guide for creating a new KMP feature module in the Meshtastic project.

## Create the Module Directory

```shell
mkdir -p feature/my-feature/{src,test,src@android,src@jvm,src@ios}/org/meshtastic/feature/myfeature
```

A source tree is a directory beside `module.yaml`: `src` and `test` are common, `src@<platform>` and `test@<platform>` per platform.

## Create `module.yaml`

```yaml
product:
  type: kmp/lib
  platforms: [jvm, android, iosSimulatorArm64, wasmJs]

apply:
  - //kmp-feature.module-template.yaml

dependencies:
  - //core/common
  - //core/navigation
  - //core/resources
  - //core/ui
  - //core/di

test-dependencies@jvm:
  - $libs.compose.multiplatform.ui.test
  - $compose.desktop.currentOs

settings:
  publishing:
    artifactId: feature-my-feature
  android:
    namespace: org.meshtastic.feature.myfeature
    minSdk: 26
    compileSdk:
      apiLevel: 37
      minorApiLevel: 2
```

`kmp-feature.module-template.yaml` applies `kmp-library`, `kmp-compose` and `metro`, adds the Compose, Navigation 3, Lifecycle and `metrox-viewmodel-compose` dependencies, and puts `core/testing` on the tests. Set the Android `namespace` yourself: a hyphenated directory name is not a valid package name. Copy a sibling such as `feature/discovery/module.yaml` for the rest of the settings.

## Register in `project.yaml`

Add your module to the `modules:` list:

```yaml
modules:
  # ...existing modules...
  - feature/my-feature
```

## Contribute bindings

There is no DI module class to write. Annotate each class where it lives and Metro's `AppScope` aggregation picks it up:

```kotlin
@ViewModelKey
@ContributesIntoMap(AppScope::class, binding<ViewModel>())
class MyFeatureViewModel(private val nodeRepository: NodeRepository) : ViewModel()

@SingleIn(AppScope::class)
@ContributesBinding(AppScope::class)
class MyFeatureRepositoryImpl(...) : MyFeatureRepository
```

A composable gets its dependencies through a ViewModel: inject them into the ViewModel's constructor and take the ViewModel as a default parameter (`viewModel: MyFeatureViewModel = metroViewModel()`). It never reads the graph itself.

## Make the graphs see the module

Each host's `@DependencyGraph` (`AndroidAppGraph`, `DesktopAppGraph`, `WebAppGraph`) aggregates contributions from its classpath, so the module only has to be a dependency of the host:
- `appShell/module.yaml`, `desktopApp/module.yaml` and `android-app.module-template.yaml` (the template both Android apps share), each with a `- //feature/my-feature` line
- `webApp/module.yaml`, only for a module whose `platforms:` include `wasmJs`; the `web` path filter in `.github/workflows/pull-request.yml` already covers every directory under `core/` and `feature/`

## Add Navigation Routes

In `core/navigation/src/org/meshtastic/core/navigation/Routes.kt`:

```kotlin
@Serializable
sealed interface MyFeatureRoute : Route {
    @Serializable data object MyFeatureGraph : MyFeatureRoute, Graph
    @Serializable data object MyFeatureHome : MyFeatureRoute
}
```

A new sealed route interface also has to be registered in `MeshtasticNavSavedStateConfig`
(`core/navigation/.../NavigationConfig.kt`) with `subclassesOfSealed<MyFeatureRoute>()`, or saving the
back stack fails to serialize its routes. Add an instance of each new route to `allRouteInstances` in
`NavigationConfigTest`, which round-trips every route through saved state.

## Create Navigation Entries

`feature/my-feature/src/org/meshtastic/feature/myfeature/navigation/MyFeatureNavigation.kt`:

```kotlin
package org.meshtastic.feature.myfeature.navigation

import androidx.navigation3.runtime.EntryProviderScope
import androidx.navigation3.runtime.NavBackStack
import androidx.navigation3.runtime.NavKey
import org.meshtastic.core.navigation.MyFeatureRoute

fun EntryProviderScope<NavKey>.myFeatureGraph(backStack: NavBackStack<NavKey>) {
    entry<MyFeatureRoute.MyFeatureGraph> {
        MyFeatureScreen(onNavigateUp = { backStack.removeLastOrNull() })
    }
    entry<MyFeatureRoute.MyFeatureHome> {
        MyFeatureScreen(onNavigateUp = { backStack.removeLastOrNull() })
    }
}
```

Both the graph sentinel (`MyFeatureRoute.MyFeatureGraph`) and the primary screen (`MyFeatureRoute.MyFeatureHome`)
navigate to the same composable, so the feature is reachable via either a top-level push or a deep-link graph
push — the same pattern `feature:wifi-provision` and `feature:firmware` use.

Then wire it up: add the module to `appShell/module.yaml` and call `myFeatureGraph(backStack)` from
`sharedNavGraph` in `appShell`'s `MeshtasticMainScreen.kt`, alongside the other features' entries functions, so
the Android, desktop and web hosts all show it. A module with no web target is called from `appShell`'s
`src@nonWeb` behind an `expect`, as `mapGraph` is. See [Navigation Entry Registration](navigation-and-deep-links.md#navigation-entry-registration).

## Source Tree Guidelines

| Source tree | Contains |
|-----------|----------|
| `src` | Models, ViewModels, shared UI, DI module, navigation |
| `src@android` | Android-specific implementations (e.g. platform APIs) |
| `src@jvm` | Desktop-specific implementations |
| `src@ios` | iOS-specific implementations |
| `test` | Shared unit tests |

## Testing Expectations

Every feature module should have:
- Unit tests in `test` for business logic
- UI tests using `compose-multiplatform-ui-test` where appropriate
- No test dependency on other feature modules

## Checklist

- [ ] Module directory created
- [ ] `module.yaml` applying `kmp-feature.module-template.yaml`, with its dependencies
- [ ] Added to `project.yaml`
- [ ] If the module has tests, they run in CI: the `test` job in `.github/workflows/reusable-check.yml` runs `./kotlin test -p <platform>` over every module in `project.yaml`
- [ ] If the module is user-facing, a page under `docs/en/user/` and a `MODULE_TO_DOCS` entry for it in `scripts/check-doc-coverage.js`; the check fails when a listed module's page is missing, and a module with no entry needs no page
- [ ] Classes annotated with `@SingleIn(AppScope::class) @ContributesBinding(AppScope::class)` or `@Inject`, and ViewModels with `@ViewModelKey @ContributesIntoMap(AppScope::class, binding<ViewModel>())`; no per-module DI class
- [ ] Module is a dependency of the hosts (`appShell`, `desktopApp` and the Android template; `webApp` for web)
- [ ] Routes added to `Routes.kt`, the sealed interface registered in `NavigationConfig.kt`, and an instance of each route in `NavigationConfigTest`
- [ ] Navigation entries registered
- [ ] `./kotlin build -p jvm -p android -p iosSimulatorArm64` passes
- [ ] `./kotlin test -m my-feature -p jvm` passes
