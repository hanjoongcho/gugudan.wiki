[한국어](릴리스-히스토리) · **English** · [Home](Home-en)

# Release History

> **This wiki page is a mirror.** The canonical document (SSOT) is [`docs/release-history.en.md`](https://github.com/hanjoongcho/gugudan/blob/main/docs/release-history.en.md) in the repository; where this page differs, the repository document wins.

`hanjoongcho/gugudan` ships as SemVer `v*` tags. Pushing a tag makes GitHub Actions run the unit tests and a signed release build, then attach `app-release.apk` to the Release. Dates below are GitHub Release publication times in Korea time (Asia/Seoul).

| Version | versionCode | Published (KST) | DB version | Highlights |
| --- | --- | --- | --- | --- |
| [v0.10.0](https://github.com/hanjoongcho/gugudan/releases/tag/v0.10.0) | 11 | 2026-12-23 05:58 | 4 | Minimal cat `3×4` launcher icon and the app primary color aligned to the launcher teal tone. Added the launcher icon to the README. |
| [v0.11.0](https://github.com/hanjoongcho/gugudan/releases/tag/v0.11.0) | 12 | 2026-12-23 06:40 | 4 | Restored the app theme to its original coral (`#FF6B35`) and recolored the cat `3×4` launcher icon to match. |
| [v0.12.0](https://github.com/hanjoongcho/gugudan/releases/tag/v0.12.0) | 13 | 2026-12-23 07:05 | 4 | Launcher app name changed — `구구단 게임` in Korean, `Times Table` in English. **Current latest release.** |

- The first release is [v0.0.1](https://github.com/hanjoongcho/gugudan/releases/tag/v0.0.1) (versionCode 1, 2026-12-04 11:56); the full v0.0.1–v0.9.0 table is in the canonical document.
- The DB grew from 1 in v0.2.0 → 2 in v0.3.0 → 3 in v0.7.0 → 4 in v0.8.0, and v0.9.0 through v0.12.0 stayed at 4.

The full table of tags, versionCodes, dates, DB versions, and PR links, plus the timeline and the release procedure, is in the canonical document [`docs/release-history.en.md`](https://github.com/hanjoongcho/gugudan/blob/main/docs/release-history.en.md).
