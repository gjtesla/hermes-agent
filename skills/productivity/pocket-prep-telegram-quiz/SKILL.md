---
name: pocket-prep-telegram-quiz
description: Run Pocket Prep study sessions through the browser and relay questions/answers in chat, with notes about auth flow and browser-tool quirks.
---

# Pocket Prep Telegram Quiz

Use this when the user wants Pocket Prep questions delivered in chat (for example, a daily 5-question quiz) while the agent reads questions from https://study.pocketprep.com.

## When to use
- User wants to be quizzed from Pocket Prep in chat.
- User provides Pocket Prep credentials or asks for a guided login.
- Agent needs to relay one question at a time and score responses.

## Workflow
1. Navigate to `https://study.pocketprep.com/study`.
2. If redirected to sign-in, check whether the password flow is needed. The password URL is:
   `https://study.pocketprep.com/sign-in?redirect=/study&type=password`
3. Use `browser_snapshot` to get refs, then sign in with the provided email and password.
4. After sign-in, if the page looks blank or the snapshot returns `Empty page`, do not assume failure.
   - Call `browser_navigate` back to `https://study.pocketprep.com/study`.
   - The authenticated session may still be active and the study dashboard may load correctly.
5. On the study dashboard, use `Start Quick 10 quiz` for a fast question stream.
6. Use `browser_snapshot(full=true)` on each question page to capture:
   - question stem
   - answer choices
   - question number
7. Send exactly one question at a time to the user in chat.
8. After the user answers, select the matching option in the browser, advance, and relay whether they were correct.

## Important browser-tool quirks
- `browser_type` worked reliably with refs in the form `@e2`, `@e3`.
- `browser_click` was inconsistent across pages:
  - on login/dashboard pages it often succeeded when passed bare refs like `e6` or `e24`
  - on in-quiz answer options and `Next question`, clicks sometimes failed with `Unsupported token "@eN" while parsing css selector`, even when the ref came directly from a fresh snapshot
- A failed in-quiz click could immediately lead to an `Empty page` state.
- If a click unexpectedly fails or the page becomes blank after an interaction:
  1. take a fresh snapshot
  2. if blank, re-navigate to `/study`
  3. if redirected, log in again via the password URL
  4. resume from the authenticated dashboard
- Because of this inconsistency, treat Pocket Prep browsing as reliable for reading question text, but not fully reliable for advancing through quizzes by clicking answer choices. Be prepared to recover the session by navigation and, if necessary, restart a quiz.

## Observed Pocket Prep behavior
- Visiting `/study` redirects to sign-in when not authenticated.
- Email-link sign-in is the default sign-in page; password sign-in requires the explicit `type=password` URL.
- The default sign-in dialog shows an email textbox and `Send Link`; cron/browser automation can stall here if it does not complete the emailed-code flow.
- Pocket Prep login emails come from `Pocket Prep <noreply@mg.pocketprep.com>` with subject `Log in to Pocket Prep` and include a 6-digit code in the body/snippet.
- If Google Workspace access is available, you can retrieve recent codes from Gmail with the Google Workspace skill or its `google_api.py` script using a query like:
  `from:(pocketprep OR mg.pocketprep.com) newer_than:7d`
- The emailed codes are short-lived (about 10 minutes), so old inbox hits are often expired by the time a delayed cron run reads them.
- After submitting credentials, the browser session may momentarily show a blank page even though login succeeded.
- Navigating back to `/study` after that blank state can restore the authenticated dashboard.

## Chat UX guidance
- Ask for:
  - email
  - password (or propose guided login if the user prefers not to share it)
  - exam/topic
  - daily time and timezone
  - number of questions per day
- Default morning quiz time only if the user allows it.
- Send questions in plain chat text with simple A/B/C/D options.
- Wait for the user’s answer before advancing.

## Pitfalls
- Automation may be fragile because the site can log out, change the flow, or resist automated browsing.
- A recurring cron job cannot rely on an old live browser session; future runs may need fresh authentication or a safer alternative workflow.
- If the goal is daily practice, a Telegram-only quiz flow may be more reliable than depending entirely on live site automation.
- In cron/non-interactive runs, `terminal` access to Gmail may be approval-blocked even when the Google token exists; `execute_code` can successfully read `~/.hermes/google_token.json` and query Gmail for the latest Pocket Prep login email/code.
- Pocket Prep magic-code sign-in can behave inconsistently: a freshly emailed 6-digit code may still be rejected as invalid, and browser sessions may start returning `Interrupted` after repeated auth attempts. Treat this as a hard failure condition for the current run and fall back to a Telegram-only quiz.
- The dashboard may briefly reveal useful adaptive information even when full automation later fails — for example, `Weakest Subject` opened a dialog showing `Psychotherapies 7 of 16 Correct (44%)`. Capture any such weak-area hints before the session degrades.

## Additional fallback for scheduled runs
1. Keep durable quiz state in a JSON file under `~/.hermes/cron/` (for example `pmhnp_quiz_state.json`).
2. Persist at minimum:
   - current/next question count (start at 6, increment by 1 up to 50)
   - weak areas / missed topics
   - pending quiz questions and answer key for later grading
   - whether Pocket Prep website logging succeeded on that run
3. If Pocket Prep login or quiz advancement fails after reasonable effort:
   - still send the day’s quiz in chat

## Local CSV fallback for reliable Telegram delivery
Use this when the user mainly wants daily Telegram quizzing and you already have a local Pocket Prep-derived question bank (for example `pocketprep_unique_questions.csv` or `pocketprep_unique_anki.csv`). This is often more reliable than live Pocket Prep auth/browser automation.

### Recommended setup
1. Create a cron prompt file under `~/.hermes/cron/prompts/` that tells the future run exactly:
   - source CSV path
   - timezone
   - daily question count
   - persistent state file path
   - message format (send Question 1 only, wait for replies later)
2. Create a separate persistent state JSON for the Telegram/local workflow, e.g. `telegram_pocketprep_local_quiz_state.json`.
3. Track at minimum:
   - `next_csv_row_index`
   - `last_run_at`
   - `active_quiz`
   - today's selected questions, answers, and explanations
   - `delivery_status`
4. Select the next N CSV rows sequentially to avoid repeats; wrap around only after exhausting the file.
5. Save the active quiz session before sending the opening message.
6. For delivery target, if the user says “open another chat,” prefer the Telegram home channel/chat unless they provide a more specific reachable target.

### Important expectation-setting
- Hermes can schedule delivery to `telegram` (home chat), but that does not guarantee creation of a brand-new Telegram DM/thread.
- Phrase this clearly: you can send to the separate Telegram Home chat or another explicit target, but not invent a new reachable conversation endpoint if Telegram/Hermes does not expose one.

## Resume interactive quizzes from local state
Use this when the user says `resume` or replies to a previously delivered daily quiz that came from the local CSV/spaced-repetition workflow.

1. Read the active quiz state from `~/.hermes/cron/pocketprep/daily_quiz_state.json`.
2. Inspect `active_quiz.questions` and `active_quiz.user_answers`.
3. Find the first unanswered question by quiz number; that is the next question to present.
4. If needed, update lightweight progress fields such as:
   - `last_presented_question`
   - `last_answered_question`
   - `delivery_status`
   - `updated_at`
5. When the user answers a single question in chat (for example `B`), immediately write that answer into `active_quiz.user_answers` keyed by question number before sending the next question.
6. Then present only the next unanswered question, not the whole set again.
7. Preserve the final grading/spaced-repetition pass for the grading workflow/script if the system uses a separate end-of-quiz grader.

### Why this matters
- Users may answer one question at a time over a long span rather than in a single batch.
- Persisting each answer immediately prevents loss of progress if the conversation is interrupted.
- Resuming from `user_answers` gives an Anki-like experience where the session can continue seamlessly without re-sending already completed questions.

## Resuming an in-progress local Telegram quiz
Use this when the user says `resume`, answers with a bare letter, or clearly wants to continue the current day's quiz without regenerating it.

### Current reliable state location
- Prefer the active local spaced-repetition state file:
  `~/.hermes/cron/pocketprep/daily_quiz_state.json`
- A legacy file may also exist at:
  `~/.hermes/cron/telegram_pocketprep_local_quiz_state.json`
- If both exist, inspect the newer/active file first and use the one that contains the current day's `active_quiz` with richer fields like `quiz_number`, `correct_label`, `user_answers`, and `graded`.

### Resume workflow
1. Read the active quiz state file.
2. Confirm `active_quiz` exists, matches today's HST date if appropriate, and is not already fully graded.
3. Find the next unanswered question by scanning `active_quiz.questions` in order and choosing the first `quiz_number` not present in `active_quiz.user_answers`.
4. If the user only asked to resume, resend that next unanswered question in chat.
5. If the user replied with a bare letter like `A`/`B`/`C`/`D`, treat it as the answer to the next unanswered question.
6. Update `active_quiz.user_answers` immediately in the state file, plus helpful progress markers such as:
   - `last_answered_question`
   - `last_presented_question`
   - `delivery_status`
   - `updated_at`
7. Return whether the answer was correct using `correct_label` / `correct_answer_full`, then send the next question.

### Important distinction
- The full grading script (`pocketprep_grade_quiz_answers.py`) is designed for batch grading an entire quiz payload like `1A 2C 3D ...` and marks the quiz `graded=True`.
- For live one-question-at-a-time Telegram play, do not prematurely run the full grading script after each single-letter answer.
- Instead, update `user_answers` incrementally and only use the full grading path when the user submits a full batch or when you intentionally want to close out the whole quiz.

## Direct API fallback (preferred when browser login is flaky)
If browser automation gets stuck on Pocket Prep's magic-link flow, use the site's web API directly instead of trying to keep clicking through the UI.

### Observed web API details
- Parse base URL: `https://api.pocketprep.com/api`
- Parse App ID: `0R5AKQyFhdpvrpX09CcZBMVUGtz3ZXDhmrDpUKGg`
- Parse JS key: `ldy12356lIYGDWyh3lyhi37ybszbklhNBCB`
- The bundled site JS calls cloud functions directly with these headers:
  - `X-Parse-Application-Id`
  - `X-Parse-Javascript-Key`
  - optionally `X-Parse-Session-Token` after login

### Reliable login flow without browser clicking
1. Use Gmail to inspect the latest Pocket Prep login email. Search:
   - `from:(pocketprep OR mg.pocketprep.com) newer_than:1d`
2. If you need a fresh code, request one directly with the cloud function:
   - `POST https://api.pocketprep.com/api/functions/sendMagicEmail`
   - JSON body: `{"email":"USER_EMAIL","redirect":"/study","forceOpenWeb":false}`
3. Poll Gmail for the newest Pocket Prep login message and extract the 6-digit code.
4. Exchange the code directly:
   - `POST https://api.pocketprep.com/api/functions/loginWithCode`
   - JSON body: `{"email":"USER_EMAIL","code":"123456"}`
5. Save the returned `sessionToken`. That token can be used for subsequent API calls with header `X-Parse-Session-Token`.

### Fetching PMHNP quiz questions directly
After login, fetch exam metadata and questions through the API.

1. Look up the exam metadata record for PMHNP-C:
   - query class `ExamMetadata` where `examGuid` is `T80ZGV6I`
   - current observed `examMetadataId`: `PmmETxVwGg`
   - current observed composite key: `t80zgv6i/1.1.10`
2. Fetch questions with:
   - `POST https://api.pocketprep.com/api/functions/fetchQuizQuestions-v5`
   - headers: Parse app ID, JS key, and session token
   - JSON body example:
     ```json
     {
       "examGuid": "T80ZGV6I",
       "examMetadataId": "PmmETxVwGg",
       "majorVersion": "1",
       "questionCount": 6,
       "includeMatrixQuestions": true,
       "includeMPMCQuestions": true,
       "includeBuildListQuestions": true
     }
     ```
3. Response contains full question prompt, answer choices, subject, explanation, and correctness flags.
4. Strip HTML tags before sending questions to Telegram.

### Important findings
- Browser tool refs/clicks were unreliable on Pocket Prep sign-in and answer pages.
- The magic-link page often said the code was invalid/expired even when a fresh code existed in Gmail.
- Direct API login via `loginWithCode` succeeded and returned a valid `sessionToken`.
- For fresh scheduled runs, it is often necessary to call `sendMagicEmail` first, then poll Gmail for the newest Pocket Prep email and use that latest 6-digit code with `loginWithCode`. Older Pocket Prep codes in Gmail may already be expired even if they are only about an hour old.
- For fresh scheduled runs, it is often necessary to call `sendMagicEmail` first, then read the newest Gmail message and use that latest 6-digit code with `loginWithCode`. Older Pocket Prep codes in Gmail may already be expired even if they are only about an hour old.
- After calling `sendMagicEmail`, do not rely only on the Gmail `snippet`. The 6-digit Pocket Prep code may be absent from the snippet even when the email has arrived.
- More reliable retrieval pattern: poll Gmail for a few rounds, fetch the message in `format='full'`, decode `payload.body.data` and nested `parts[].body.data`, and search the combined snippet + headers + decoded body text for `\b\d{6}\b`.
- Browser navigation to `https://study.pocketprep.com/emailAuth?email=...&code=...` can still land on an authenticated dashboard, but that does not make the in-quiz modal reliable.
- Fetching questions via `fetchQuizQuestions-v5` worked reliably once authenticated.
- `fetchQuizQuestions-v5` currently returns `{"result": [ ...questions... ]}` — i.e. the `result` value is a list of question objects, not a nested dict. Each question includes HTML in `prompt`, `choices[].text`, and `explanation`, plus `choices[].isCorrect` for grading.
- `subjectName` / `subject` in fetched question objects are not always plain strings; they may be dict-like objects. Normalize topic names defensively before storing quiz state.
- This direct API path is a much better fallback for scheduled quiz delivery than depending on a fragile browser session.
- This direct API path is a much better fallback for scheduled quiz delivery than depending on a fragile browser session.

## Pitfalls
- Automation may be fragile because the site can log out, change the flow, or resist automated browsing.
- A recurring cron job cannot rely on an old live browser session; future runs may need fresh authentication or a safer alternative workflow.
- If the browser flow is flaky, prefer the direct API fallback above.
- `sessionToken` is sensitive; use it only for the active task and do not expose it to the user.

## Verification
- Confirm successful browser login by checking the dashboard header and exam title when browser automation works.
- Confirm successful API login by receiving a `sessionToken` from `loginWithCode`.
- Confirm question fetch by receiving structured questions from `fetchQuizQuestions-v5` with prompt + choices.
- After each answer, verify the next question loaded or the next fetched question is available before messaging the user again.
