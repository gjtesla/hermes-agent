---
name: daily-pocketprep-local-telegram-quiz
description: Use a local Pocket Prep unique-questions CSV to send a daily 5-question Telegram quiz at 6 AM HST, track topic-level performance, adapt difficulty, trigger review-reset days after poor scores, and send weekly progress summaries.
---

# Daily Pocket Prep local Telegram quiz

Use this when the user wants a reliable daily Pocket Prep quiz in Telegram without depending on live Pocket Prep browser login.

## When to use
- The user already has a local Pocket Prep-derived question bank on disk.
- The user wants a recurring daily quiz in Telegram.
- The workflow must persist the active quiz and cumulative score.

## User-specific current paths
- Source CSV (current observed path):
  `/Users/gil/Documents/Project Archive/06_Coursework_and_Homework/automation_out/pocketprep_unique_questions.csv`
- Legacy older path that may still appear in scripts:
  `/Users/gil/Documents/New project/automation_out/pocketprep_unique_questions.csv`
- Helper scripts:
  - `~/.hermes/scripts/pocketprep_prepare_daily_quiz.py`
  - `~/.hermes/scripts/pocketprep_grade_quiz_answers.py`
  - `~/.hermes/scripts/pocketprep_weekly_summary.py`
- State file:
  `~/.hermes/cron/pocketprep/daily_quiz_state.json`
- Answer-key override file for known bad source rows:
  `~/.hermes/cron/pocketprep/answer_overrides.json`
- Timezone:
  `Pacific/Honolulu`
- Default cadence:
  5 questions daily at 6:00 AM HST

## What the prepare script does
`pocketprep_prepare_daily_quiz.py`:
1. Loads the local CSV.
2. Reads per-question memory from the state JSON.
3. Builds a 5-question set using active recall:
   - due spaced-review questions first
   - weak questions missed before
   - fresh questions to keep coverage expanding
4. Writes the active quiz, cumulative stats, and per-question memory to the state JSON.
5. Reuses the same quiz if run again on the same HST date and it has not been graded yet.
6. Prints a JSON payload containing a ready-to-send Telegram message, including a short focus summary like `4 weak-spot repeat, 6 new`. 

Run it with:
```bash
python3 ~/.hermes/scripts/pocketprep_prepare_daily_quiz.py
```

## What the grading script does
`pocketprep_grade_quiz_answers.py`:
1. Reads the active quiz from the state JSON.
2. Parses user answers like `1A 2C 3B 4D 5A 6C 7B 8D 9A 10C` and common Telegram punctuation variants like `1. B 2. D 3.C 4-A 5:d`.
3. Grades against the stored answer key.
4. Updates cumulative totals in the state JSON.
5. Updates per-question learning memory:
   - missed questions come back quickly
   - correct questions are pushed farther out using a simple spaced-review interval
   - repeated success increases spacing over time
6. Prints a JSON payload containing a ready-to-send grading summary with a short active-recall update and next-review timing.

Run it with:
```bash
python3 ~/.hermes/scripts/pocketprep_grade_quiz_answers.py '1A 2C 3B 4D 5A 6C 7B 8D 9A 10C'
```

## Cron setup pattern
Create a cron job that:
- runs daily at `0 6 * * *`
- delivers to the intended Telegram chat
- uses the prepare script as the attached cron `script`
- uses a prompt like this:

```text
You are running the user's daily Pocket Prep Telegram quiz.

The attached script has already prepared today's quiz and printed JSON containing:
- a ready-to-send message in `message`
- the active quiz metadata and state path

Tasks:
1. Read the injected JSON context from the script output.
2. Send the `message` text to the user exactly as the daily quiz.
3. Keep the tone like a real practice-question set, not like Anki flashcards.
4. Remind the user to work through each full stem before answering and to reply with all 5 answers in one line, for example: 1A 2B 3C 4D 5A.
5. Do not reveal the answer key.
6. Do not generate a new quiz yourself; rely on the script-prepared state.
```

## How to grade later when the user replies
When the user sends answers in chat:
1. Check that the message looks like quiz answers, usually containing numbered answer pairs.
2. Run:
```bash
python3 ~/.hermes/scripts/pocketprep_grade_quiz_answers.py '<USER_ANSWER_TEXT>'
```
3. Parse the JSON output.
4. Send the `message` field back to the user.
5. If needed, mention the cumulative score from the JSON.
6. Use the returned weak-topic summary to explain what the next few quiz days will emphasize.

## Ad hoc chat burst mode
- When the user asks for a small live quiz burst in chat, generate 5 questions from the same local Pocket Prep CSV instead of the full daily set.
- Track each ad hoc burst in a small JSON state file such as `~/.hermes/cron/pocketprep/chat_quiz_state.json` with:
  - date/time
  - questions asked
  - user answers
  - correct/incorrect results
  - inferred weak topics
- After grading an ad hoc burst, bias the next 5 questions toward recently missed topics while still mixing in some new material.
- If the source bank contains a bad answer key that is contradicted by the explanation, trust the explanation/standard clinical knowledge and record the correction in `answer_overrides.json`.

## Weekly progress summary
- A companion script can summarize the last 7 days:
```bash
python3 ~/.hermes/scripts/pocketprep_weekly_summary.py
```
- Recommended cron schedule: `20 6 * * 0` for Sunday 6:20 AM HST.
- The weekly summary reports:
  - quizzes graded
  - overall and average score
  - trend over the week
  - weakest inferred topics
  - strongest topics
- Store weekly snapshots in the same state JSON under `weekly_summaries`.

## Live chat adaptive burst workflow
- For on-demand study in chat, use 5-question bursts and store state in `~/.hermes/cron/pocketprep/chat_quiz_state.json`.
- After each burst, append:
  - asked CSV row indexes
  - user answers
  - correct/incorrect flags
  - score
  - current focus areas
- Before generating the next burst, read the prior chat state and bias selection toward recently missed areas first.
- If the user explicitly wants mostly weak-area targeting, prioritize weak-topic review over novelty for the next burst.
- Common recurring misses to watch for include:
  - family therapy founder/model questions
  - family technique questions such as genogram/boundaries
  - anxiety/PTSD scale questions such as HAM-A vs CAPS
  - CAM evidence/interaction questions such as biofeedback or tryptophan with SSRIs/MAOIs
- Unless the user asks for entirely fresh material, still mix in a little review/new coverage so the set does not become too repetitive.
- When grading a burst, repeat each full question, show the user's answer, show the correct answer, and include a brief reasoning explanation for why that answer is correct.
- In daily grading too, repeat each full question with the user's answer, the correct answer, and the explanation so the review stays retrieval-based rather than flashcard-like.

## Source-bank reliability guardrails
- The local CSV contains some bad answer keys.
- When selecting ad hoc live-chat questions, prefer rows where the answer text is supported by the explanation.
- If the explanation contradicts the listed answer key, trust the explanation / standard clinical knowledge and add an override to `answer_overrides.json`.
- When grading, if a known bad-key item appears, count the clinically correct answer as correct and tell the user the bank key is wrong.

## Active recall behavior
- The state file stores `question_stats` keyed by CSV row index.
- Each question tracks at least seen count, correct count, incorrect count, streak, ease, interval days, and next due date.
- The state file also stores `topic_stats` so the system can keep resurfacing weak topic areas, not just individual missed questions.
- Topics are inferred heuristically from question text, explanation text, and references because the local CSV does not expose explicit subject columns.
- Daily sets intentionally mix weak spots with new material so the user keeps retrieving old content instead of just cramming forward.
- Missed questions are prioritized again soon.
- Questions answered correctly multiple times move farther out in the rotation.
- Daily mode adapts to performance:
  - strong recent scores can trigger a stretch day with harder new material
  - middling scores stay balanced
  - lower recent scores bias the set toward support/review
  - very poor recent scores trigger a review-reset day with no new questions if enough review material exists

## Important assumptions and limitations
- This workflow is based on the local unique-question CSV, not the live Pocket Prep website.
- The default automation expects the user to answer in one combined message rather than one question at a time, but the live chat experience can be switched to interactive voice/text one-question-at-a-time delivery when the user prefers that format.
- The CSV answer key is treated as source-of-truth unless a known bad row has been corrected in `answer_overrides.json`.
- If a question explanation clearly contradicts the CSV answer key, add a row-index override instead of silently trusting the source CSV.
- Re-running the grading script for the same quiz will fail once that quiz is marked graded.
- Re-running the prepare script after a same-day quiz has already been graded will generate a fresh same-day quiz, which is useful for testing but should be avoided in normal user-facing operation.

## Verification checklist
- Confirm the CSV exists and can be parsed.
- Confirm the prepare script prints valid JSON with `message`.
- Confirm the cron job schedule is `0 6 * * *` with `Pacific/Honolulu` assumptions handled by the environment/user timezone.
- Confirm the grading script updates `questions_correct` and `questions_answered` in the state file.
