<!--
SPDX-FileCopyrightText: 2026 Saalim Quadri <danascape@gmail.com>
SPDX-License-Identifier: Apache-2.0
-->

# PVOT app template

The starting point for every new PVOT-OSS Android app: Kotlin, Jetpack Compose on
[PvotLib](https://github.com/PVOT-OSS/PvotLib), Hilt, and the module, package and build layout of the
PVOT-OSS coding standard.

## What's inside

| path | what |
|---|---|
| `app/` | `:app` — `Application`, `MainActivity`, `AppScaffold`, one feature package per screen (`home/`) |
| `core/model/` | `:core:model` — pure Kotlin models, no Android |
| `core/data/` | `:core:data` — repositories and their Hilt bindings |
| `build-logic/convention/` | `pvot.android.application`, `pvot.android.library`, `pvot.android.compose`, `pvot.hilt`, `pvot.jvm.library`, and `pvot.quality.spotless` and `pvot.quality.detekt`, which every other plugin applies |
| `config/detekt/detekt.yml` | detekt rules, with the Compose rules |
| `lint.xml` | Android lint severity overrides, empty by default |
| `AGENTS.md` | rules for AI coding agents working in the app |
| `docs/adr/` | architecture decision records and their template |
| `gradle/libs.versions.toml` | every version, in one place |
| `fastlane/`, `PrivacyPolicy.md` | store listing and privacy policy, kept true to the code |
| `REUSE.toml`, `LICENSES/` | REUSE 3.3 licensing |
| `.github/workflows/` | build, DCO and REUSE checks from `PVOT-OSS/workflows` |

The `home` feature shows the state pattern every screen follows: the ViewModel exposes one
`StateFlow<UiState<…>>` and takes events through `onEvent`; the screen draws loading, error, empty
and content states with PvotLib components.

## Start a new app

```sh
tools/new-app.py --name Notes --package org.prauga.notes --repo PvotNotes --dest ~/apps/Notes
```

This copies the template, renames the package, application ID, app name, theme and `Application`
class, and points the REUSE, privacy policy and store metadata at the new repo. Then replace the
`home` feature with the app's first screen, write the store descriptions and privacy policy for what
the app really does, and set `pvot.minSdk` in `gradle.properties` if it needs more than 27.

A small app can drop `:core:model` and `:core:data`; a large one adds `:feature:<name>` modules.

## Keep an app in step

```sh
tools/drift.py ~/apps/Notes
```

Lists the shared files (build logic, wrapper, CI, editorconfig, detekt config, `AGENTS.md`, ADR
template) and toolchain and quality-tool versions
where the app differs from the template, so a toolchain bump made here can be copied across
deliberately.

## Build and check

```sh
./gradlew spotlessCheck detekt dependencyGuard :quality:konsist:test lintDebug testDebugUnitTest assembleDebug assembleRelease
```

CI runs the same checks except `assembleRelease`. `./gradlew spotlessApply` formats Kotlin and
Gradle scripts with ktfmt (kotlinlang style) and fixes trailing whitespace and final newlines.
detekt runs without a baseline. Lint aborts on errors; `lint.xml` holds severity overrides.

An app adopting these checks with existing lint issues can freeze them in a baseline: create
`<module>/lint-baseline.xml` containing `<issues/>`, run `./gradlew :<module>:updateLintBaseline`,
and commit it. The baseline only ever shrinks; new code never goes into it.

JDK 21 and the Android SDK are required. PvotLib comes from its Maven repository. To build
it from source instead, put a checkout or submodule in `PvotLib/`; the build picks it up when present.
