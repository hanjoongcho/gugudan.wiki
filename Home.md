**한국어** | [English](Home-en)

# 구구단 게임 (Gugudan) 위키

> **이 위키는 열람용 미러입니다.** 정본(SSOT)은 저장소의 [`docs/`](https://github.com/hanjoongcho/gugudan/tree/main/docs) 문서이며, 이 위키와 저장소 문서가 다르면 저장소 문서가 기준입니다.

2단부터 9단까지, 그리고 도전 범위에서는 10단부터 19단까지 연습하는 **오프라인 안드로이드 구구단 게임**입니다. 서버·계정·네트워크가 없고, 점수·오답·별점·랭킹 기록이 모두 기기 안에 남습니다. 화면 문구는 기기 언어 설정에 따라 한국어와 영어로 자동 전환됩니다.

| 항목 | 내용 |
| --- | --- |
| 최신 릴리스 | [v0.12.0](https://github.com/hanjoongcho/gugudan/releases/tag/v0.12.0) (versionCode 13, 2026-12-23) |
| 앱 이름 | 한국어 `구구단 게임` · 영어 `Times Table` |
| 패키지 | `me.blog.korn123.gugudan` |
| 지원 버전 | Android 8.0 (API 26) 이상 |
| 기술 스택 | Kotlin 2.4.21 · Jetpack Compose · MVVM · Room |
| 라이선스 | GPL-3.0 |
| 저장소 | [hanjoongcho/gugudan](https://github.com/hanjoongcho/gugudan) |

## 무엇을 할 수 있나요

- **게임 모드 3종 + 복습** — 단별 연습(10문제) · 랜덤 퀴즈(10문제) · 60초 타임어택, 그리고 오답 노트에서 시작하는 오답 집중 연습.
- **답 입력 2종** — 정답을 포함한 4지선다와 0\~9 숫자 키패드 직접 입력. 홈에서 다음 게임에 쓸 방식을 미리 고릅니다.
- **연습 범위 2종** — 기본 `2~9단`(×1\~×9)과 확장 `10~19단`(×1\~×19, 최대 `19 × 19 = 361`).
- **구구단 표(학습표)** — 고른 범위의 단을 `N × 1`부터 끝까지 한 화면에서 보고, 그 자리에서 10문제 연습으로 이어집니다.
- **오답 노트** — 틀린 문제를 Room DB에 영구 저장하고, 많이 틀린 순서로 다시 풀어 봅니다.
- **단별 정복 별점** — 한 단을 10문제로 끝내면 정확도에 따라 `★☆☆`\~`★★★`를 받고, 2\~9단 전체 24개 별을 모읍니다.
- **로컬 명예의 전당** — 60초 타임어택 점수 Top 10과 10문제 최단시간 Top 10을 연습 범위·답 입력 방식 4개 조합별로 겨룹니다.
- **소리·진동 피드백** — 정답·오답·5콤보·신기록 순간에 합성 효과음과 진동을 주고, 홈과 플레이 화면에서 각각 끌 수 있습니다.

## 위키 목차

| 페이지 | 정본 문서 | 내용 |
| --- | --- | --- |
| [게임 가이드](게임-가이드) | [`docs/game-guide.ko.md`](https://github.com/hanjoongcho/gugudan/blob/main/docs/game-guide.ko.md) | 연습 범위, 답 입력 방식, 게임 모드, 구구단 표, 화면별 사용법, 오답 노트, 소리·진동 설정 |
| [점수·별점·랭킹 규칙](점수-별점-및-랭킹-규칙) | [`docs/scoring-stars-and-ranking.ko.md`](https://github.com/hanjoongcho/gugudan/blob/main/docs/scoring-stars-and-ranking.ko.md) | 점수·콤보 공식, 단별 정복 별점 기준, 60초 타임어택 명예의 전당, 10문제 최단시간 랭킹 규칙 |
| [아키텍처 및 DB 스키마](아키텍처-및-DB-스키마) | [`docs/architecture.ko.md`](https://github.com/hanjoongcho/gugudan/blob/main/docs/architecture.ko.md) | 기술 스택, 저장소·패키지 구조와 계층 규칙, 수동 DI, Room DB v1→v4 테이블·마이그레이션, 테스트 전략, 빌드·CI |
| [릴리스 히스토리](릴리스-히스토리) | [`docs/release-history.ko.md`](https://github.com/hanjoongcho/gugudan/blob/main/docs/release-history.ko.md) | `v0.0.1` \~ `v0.12.0` 릴리스 태그·날짜·주요 변경사항 |

## 설치

- 최신 APK는 [Releases](https://github.com/hanjoongcho/gugudan/releases/latest)에서 `app-release.apk`로 내려받습니다.
- 릴리스는 `v*` 형식의 SemVer 태그로 배포되며, 태그를 푸시하면 GitHub Actions가 단위 테스트와 서명된 릴리스 APK 빌드를 거쳐 Release에 APK를 자동 첨부합니다.
- 최소 지원 버전은 Android 8.0(API 26)입니다.

## 이 위키의 기준

이 위키는 저장소 `docs/` 정본 문서를 열람용으로 요약한 미러입니다. 모든 수치·규칙·날짜의 기준은 2026-12-23 `hanjoongcho/gugudan` `origin/main`(커밋 `8ce82fe`, `v0.12.0`)의 코드와 저장소 문서, GitHub 릴리스 데이터입니다. 위키와 저장소 문서가 어긋나면 저장소 문서가 기준입니다.

- 저장소: <https://github.com/hanjoongcho/gugudan>
- 이슈: <https://github.com/hanjoongcho/gugudan/issues>
- 릴리스: <https://github.com/hanjoongcho/gugudan/releases>
