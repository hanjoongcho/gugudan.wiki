[한국어](아키텍처-및-DB-스키마) · **English** · [Home](Home-en)

# Architecture & Database

> **This wiki page is a mirror.** The canonical document (SSOT) is [`docs/architecture.en.md`](https://github.com/hanjoongcho/gugudan/blob/main/docs/architecture.en.md) in the repository; where this page differs, the repository document wins.

## Summary

- **Structure** — one module `:app` split into `ui` / `domain` / `data` / `model` packages in an MVVM arrangement. A single `StateFlow<GugudanUiState>` in `GugudanViewModel` is the single source of truth for screen state, and DI is **manual**, wired in `GugudanApplication`. There is no server, account, or network.
- **Tech stack** — Kotlin 2.4.21, Jetpack Compose (BOM `2026.09.00`) · Material 3 `1.4.0`, Android Gradle Plugin 9.4.1, Gradle 9.6.0, JDK 17, `compileSdk` 37 / `targetSdk` 37 / `minSdk` 26. Package `me.blog.korn123.gugudan`, current `versionCode` 13 / `versionName` `v0.12.0`.
- **Data** — Room 2.8.5 + KSP 2.3.15, DB `gugudan.db` version 4. Tables are `wrong_answers` (v1), `table_mastery` (v2), `hall_of_fame_entries` (v3), and `speed_ranking_entries` (v4); migrations are `MIGRATION_1_2`, `MIGRATION_2_3`, and `MIGRATION_3_4`. Settings live in `SharedPreferences` `gugudan_prefs`.
- **Layer rules** — `ui → model, domain, data(repository interfaces)`, `data → model, domain`, `domain → model`, `model → (none)`. `model` and `domain` have no Android imports.
- **Tests** — all in `app/src/test` (JVM) with JUnit and Robolectric: as of 2026-12-23, **25 test classes across 24 files plus 4 in-memory fake DAOs, with 137 `@Test` methods**. There is no `app/src/androidTest` source set and no Compose UI test.
- **Build and CI** — pushing a `v*` tag runs `.github/workflows/gugudan-release-apk.yml`, which runs `./gradlew testDebugUnitTest assembleRelease`, verifies the signature with `apksigner`, and attaches `app-release.apk` to the GitHub Release.

The full repository layout, per-package files, DB table columns, migrations, test strategy, and build procedure are in the canonical document [`docs/architecture.en.md`](https://github.com/hanjoongcho/gugudan/blob/main/docs/architecture.en.md).
