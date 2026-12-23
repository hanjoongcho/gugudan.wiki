[한국어](점수-별점-및-랭킹-규칙) · **English** · [Home](Home-en)

# Scoring, Stars & Ranking

> **This wiki page is a mirror.** The canonical document (SSOT) is [`docs/scoring-stars-and-ranking.en.md`](https://github.com/hanjoongcho/gugudan/blob/main/docs/scoring-stars-and-ranking.en.md) in the repository; where this page differs, the repository document wins.

## Summary

- **Score and combo** — a correct answer is worth a base **10 points** plus a combo bonus of **(`combo` − 1) × 2 points**, capped at **+10 points** (6 combo and above), so at most **20 points** per question. A miss scores nothing and resets the combo to 0. A perfect 10-question run with the combo unbroken scores at most **170 points**.
- **Accuracy** — `correct ÷ questions answered × 100` floored to an integer. The result encouragement has three tiers: 100%, 80% or above, and everything else.
- **Table mastery stars** — awarded only when a single table is practised for 10 questions to the end: 100% `★★★`, 80% or above `★★☆`, anything else `★☆☆`. `table_mastery` keeps only the best accuracy and best stars per table, and the collectable total is 8 tables × 3 = **24 stars**. Other modes and the extended 10–19 range earn no stars.
- **60-second time-attack Hall of Fame** — registered once per round from a time-attack result screen with a score above 0. A nickname is up to 12 characters (trimmed, inner spaces collapsed); the latest nickname lives in `SharedPreferences` (`gugudan_prefs` / `hall_of_fame_nickname`). Each of the four practice-range × answer-input combinations keeps a Top 10 in `hall_of_fame_entries`, ordered by **score↓ → accuracy↓ → max combo↓ → earlier achievement time → id**.
- **Fastest 10-question ranking** — only table practice and the random quiz (10 questions) are timed, and only a run with **all 10 answers correct (10/10)** can be registered. The time runs from the first question to the submission of the tenth answer on a monotonic clock since boot (`SystemClock.elapsedRealtime()`), and `speed_ranking_entries` keeps a Top 10 per combination ordered by **shorter time → earlier achievement time → id**.
- **Clearing records** — `Clear all records` asks for confirmation and clears only the Top 10 of the selected board and combination; the wrong-answer notebook, table mastery, and other combinations stay.

The exact formulas, registration conditions, ordering tables, and the files that define each rule are in the canonical document [`docs/scoring-stars-and-ranking.en.md`](https://github.com/hanjoongcho/gugudan/blob/main/docs/scoring-stars-and-ranking.en.md).
