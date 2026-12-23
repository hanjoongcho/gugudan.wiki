[한국어](Home) | **English**

# Times Table (Gugudan) Wiki

> **This wiki is a reading mirror.** The canonical documents (the single source of truth) live in the repository under [`docs/`](https://github.com/hanjoongcho/gugudan/tree/main/docs). Where the wiki and the repository documents disagree, the repository documents win.

An **offline Android multiplication-table game** for practicing the 2–9 tables, plus an extended 10–19 range. There is no server, no account, and no network: scores, wrong answers, stars, and rankings all stay on the device. On-screen text follows the device language and switches between Korean and English automatically.

| Item | Value |
| --- | --- |
| Latest release | [v0.12.0](https://github.com/hanjoongcho/gugudan/releases/tag/v0.12.0) (versionCode 13, 2026-12-23) |
| App name | `Times Table` (English) · `구구단 게임` (Korean) |
| Package | `me.blog.korn123.gugudan` |
| Minimum Android | Android 8.0 (API 26) |
| Stack | Kotlin 2.4.21 · Jetpack Compose · MVVM · Room |
| License | GPL-3.0 |
| Repository | [hanjoongcho/gugudan](https://github.com/hanjoongcho/gugudan) |

## What you can do

- **Three game modes plus review** — table practice (10 questions), random quiz (10 questions), 60-second time attack, and focused wrong-answer practice started from the notebook.
- **Two answer inputs** — four choices including the correct answer, or direct input on a 0–9 number pad. Pick the mode for the next game on the home screen.
- **Two practice ranges** — the basic `2~9` tables (×1\~×9) and the extended `10~19` tables (×1\~×19, answers up to `19 × 19 = 361`).
- **Times table (study chart)** — read every expression from `N × 1` to the end of the table on one screen, and start a 10-question practice of that table on the spot.
- **Wrong-answer notebook** — missed questions are stored permanently in a Room DB and can be solved again, most-missed first.
- **Table mastery stars** — finish a single table with 10 questions and earn `★☆☆` to `★★★` by accuracy, collecting 24 stars across the 2–9 tables.
- **Local Hall of Fame** — compete for the top 10 of the 60-second time attack and the top 10 fastest 10-question runs, split into four practice-range × answer-input combinations.
- **Sound and vibration feedback** — a synthesized cue and vibration on correct answers, misses, every 5-combo milestone, and new records, each switchable on the home and play screens.

## Wiki contents

| Page | Canonical document | What it covers |
| --- | --- | --- |
| [Game Guide](Game-Guide) | [`docs/game-guide.en.md`](https://github.com/hanjoongcho/gugudan/blob/main/docs/game-guide.en.md) | Practice ranges, answer input, game modes, times table, screen-by-screen usage, wrong-answer notebook, sound and vibration settings |
| [Scoring, Stars & Ranking](Scoring-Stars-and-Ranking) | [`docs/scoring-stars-and-ranking.en.md`](https://github.com/hanjoongcho/gugudan/blob/main/docs/scoring-stars-and-ranking.en.md) | Score and combo formula, table-mastery star criteria, 60-second time-attack Hall of Fame, fastest 10-question ranking rules |
| [Architecture & Database](Architecture-and-Database) | [`docs/architecture.en.md`](https://github.com/hanjoongcho/gugudan/blob/main/docs/architecture.en.md) | Tech stack, repository and package layout with layer rules, manual DI, Room DB v1→v4 tables and migrations, test strategy, build and CI |
| [Release History](Release-History) | [`docs/release-history.en.md`](https://github.com/hanjoongcho/gugudan/blob/main/docs/release-history.en.md) | Release tags, dates, and highlights from `v0.0.1` to `v0.12.0` |

## Download

- The latest APK is available as `app-release.apk` on [Releases](https://github.com/hanjoongcho/gugudan/releases/latest).
- Releases ship as SemVer `v*` tags; pushing a tag makes GitHub Actions run the unit tests and a signed release build, then attach the APK to the GitHub Release.
- The minimum supported version is Android 8.0 (API 26).

## Basis of this wiki

This wiki is a reading mirror that summarises the canonical documents in the repository's `docs/` directory. Every number, rule, and date here follows the code and repository documents of `hanjoongcho/gugudan` `origin/main` (commit `8ce82fe`, `v0.12.0`) and the GitHub release data as of 2026-12-23. Where the wiki and a repository document disagree, the repository document wins.

- Repository: <https://github.com/hanjoongcho/gugudan>
- Issues: <https://github.com/hanjoongcho/gugudan/issues>
- Releases: <https://github.com/hanjoongcho/gugudan/releases>
