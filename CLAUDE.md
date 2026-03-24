# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## This project: MyApplication (Android)
Android app (Kotlin, Gradle Kotlin DSL, AGP 8.10.1, Kotlin 2.0.21). minSdk 24, targetSdk 35. Currently the stock Android Studio "Navigation" template — no custom business logic yet.

- **Build:** `./gradlew assembleDebug`
- **Run unit tests:** `./gradlew test`
- **Run instrumented tests:** `./gradlew connectedAndroidTest`
- **Install on device:** `./gradlew installDebug`

**Architecture:**

Uses the Jetpack Navigation component with View Binding. `MainActivity` hosts a single `NavHostFragment` (`R.id.nav_host_fragment_content_main`) and wires up the action bar to the nav controller. The nav graph (`res/navigation/nav_graph.xml`) defines two destinations: `FirstFragment` → `SecondFragment`. Dependencies are declared in the version catalog at `gradle/libs.versions.toml`.
