[한국어](게임-가이드) · **English** · [Home](Home-en)

# Game Guide

> **This wiki page is a mirror.** The canonical document (SSOT) is [`docs/game-guide.en.md`](https://github.com/hanjoongcho/gugudan/blob/main/docs/game-guide.en.md) in the repository; where this page differs, the repository document wins.

## Summary

- **Practice range** — `2~9` (basic, ×1\~×9, largest answer `9 × 9 = 81`) and `10~19` (extended, ×1\~×19, largest answer `19 × 19 = 361`). Changing the range switches the home table chips, the times table, and the question pool of every game mode with it.
- **Two answer inputs** — `Four choices` (2×2 buttons with the correct answer and three different distractors) and `Number pad` (digits 0–9, delete (⌫), OK; up to three digits). Pick the input for the next game on the home `Answer input` split button.
- **Game modes** — table practice (10 questions, several tables selectable), random quiz (10 questions), 60-second time attack (time badge turns red at 10 seconds or less), and focused wrong-answer practice (up to 10 questions from active misses).
- **Times table** — read every expression of the selected range's tables from `N × 1` to the end on one screen, tap a row to highlight it, and use `Practice this table` to start 10 questions for that table.
- **Running a round** — correct feedback lasts 0.32 seconds and miss feedback 0.7 seconds before the next question. The result screen shows score, correct count, accuracy, max combo, and the review list.
- **Wrong-answer notebook** — missed questions are stored in the Room DB (`wrong_answers`) and listed most-missed first, with per-entry `Done`, `Clear all`, and `Start wrong-answer practice`.
- **Table mastery stars** — finishing 10 questions with a single table selected earns `★☆☆` to `★★★` by accuracy and collects 24 stars across the 2–9 tables. The extended 10–19 range does not award stars.
- **Sound · vibration** — synthesized cues and vibration on correct answers, misses, every 5-combo milestone (5, 10, 15…), game end and new records, each switchable on the home and play screens.
- **Language and back** — on-screen text comes in `values/strings.xml` (Korean) and `values-en/strings.xml` (English) and follows the device language. System back is handled in one place across the app.

The full screen-by-screen usage, the times table (2–9 and 19), the wrong-answer notebook and focused practice, and the sound and vibration settings are in the canonical document [`docs/game-guide.en.md`](https://github.com/hanjoongcho/gugudan/blob/main/docs/game-guide.en.md).
