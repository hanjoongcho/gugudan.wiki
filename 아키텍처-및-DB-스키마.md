**한국어** | [English](Architecture-and-Database) · [홈](Home)

# 아키텍처 및 DB 스키마

> **이 위키 페이지는 미러입니다.** 정본(SSOT)은 저장소 문서 [`docs/architecture.ko.md`](https://github.com/hanjoongcho/gugudan/blob/main/docs/architecture.ko.md)이며, 내용이 다르면 저장소 문서가 기준입니다.

## 요약

- **구조** — 단일 모듈 `:app` 안에서 `ui` / `domain` / `data` / `model` 네 패키지로 나눈 MVVM입니다. `GugudanViewModel`의 `StateFlow<GugudanUiState>` 하나가 화면 상태의 단일 진실 공급원(SSOT)이고, DI는 `GugudanApplication`이 만드는 **수동 DI**입니다. 서버·계정·네트워크가 없습니다.
- **기술 스택** — Kotlin 2.4.21, Jetpack Compose(BOM `2026.09.00`)·Material 3 `1.4.0`, Android Gradle Plugin 9.4.1, Gradle 9.6.0, JDK 17, `compileSdk` 37 / `targetSdk` 37 / `minSdk` 26. 패키지는 `me.blog.korn123.gugudan`, 현재 `versionCode` 13 / `versionName` `v0.12.0`입니다.
- **데이터** — Room 2.8.5 + KSP 2.3.15, DB `gugudan.db` 버전 4. 테이블은 `wrong_answers`(v1) · `table_mastery`(v2) · `hall_of_fame_entries`(v3) · `speed_ranking_entries`(v4)이고, 마이그레이션은 `MIGRATION_1_2`·`MIGRATION_2_3`·`MIGRATION_3_4`입니다. 설정은 `SharedPreferences` `gugudan_prefs`에 둡니다.
- **계층 규칙** — `ui → model, domain, data(Repository 인터페이스)`, `data → model, domain`, `domain → model`, `model → (없음)`. `model`·`domain`에는 Android import가 없습니다.
- **테스트** — 모두 `app/src/test`(JVM)의 JUnit·Robolectric 테스트로, 2026-12-23 기준 **테스트 클래스 25개(24개 파일)와 메모리 Fake DAO 4개, `@Test` 137개**입니다. `app/src/androidTest`와 Compose UI 테스트는 없습니다.
- **빌드·CI** — `v*` 태그 푸시 시 `.github/workflows/gugudan-release-apk.yml`이 `./gradlew testDebugUnitTest assembleRelease`를 실행하고, `apksigner` 검증 뒤 `app-release.apk`를 GitHub Release에 첨부합니다.

저장소 구조·패키지별 파일·DB 테이블 컬럼·마이그레이션·테스트 전략·빌드 절차 전체는 정본 문서 [`docs/architecture.ko.md`](https://github.com/hanjoongcho/gugudan/blob/main/docs/architecture.ko.md)에 있습니다.
