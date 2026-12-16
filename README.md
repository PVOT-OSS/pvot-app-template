<!--
SPDX-FileCopyrightText: 2026 Saalim Quadri <danascape@gmail.com>
SPDX-License-Identifier: Apache-2.0
-->

# PVOT app template

The starting point for every new PVOT-OSS Android app: Kotlin, Jetpack Compose on
[PvotLib](https://github.com/PVOT-OSS/PvotLib), Hilt, and the module, package and build layout of the
PVOT-OSS coding standard.

## Start a new app

```sh
tools/new-app.py --name Notes --package org.prauga.notes --repo PvotNotes --dest ~/apps/Notes
```

## Keep an app in step

```sh
tools/drift.py ~/apps/Notes
```
