---
name: journaling-timestamp-anchoring
description: In journaling chats, anchor entries to the best available timestamp source in priority order.
version: 1.0.0
author: Hermes
license: MIT
---

# Journaling Timestamp Anchoring

Use this when the user is sending journal-style updates and later asks for a summary, entry, or recap.

## Rule

Always anchor journal details to time using this priority order:

1. Matching calendar event time, if a calendar event clearly corresponds to what the user is describing.
2. Explicit time given by the user in the message.
3. The timestamp of the message text sent.

## Behavior

- Do not invent times.
- If the user gives an approximate time like "around 6" or "finished around 7:30," preserve that wording unless asked to normalize it.
- If a calendar event clearly matches, use the calendar time as the strongest anchor.
- If nothing else is available, use the timestamp of the message text sent as the journal time anchor.
- If the user sends multiple short follow-up messages in a row (for example: "Now I'm at the park" then "With Asher" then "And Jerilyn"), treat them as one journal moment anchored to that message cluster's timestamps.
- Include photo moments in recaps when the user sends an image related to the day (for example, dinner photo, cooking photo), using the image message timestamp unless a stronger time anchor exists.
- If the user later provides an explicit venue name, address, or correction for a photo/location moment, prefer that user-supplied location detail in the journal entry instead of leaving the place vague.
- When strict message-timestamp ordering conflicts with obvious real-world sequence, keep the recorded timestamp but briefly note the mismatch instead of silently rewriting history.
- When summarizing "today," separate current-day events from prior-day events even if they were discussed recently.
- When the user asks for a journal entry for a specific date, verify the date/day alignment first and avoid pulling in notes from adjacent days just because they were discussed nearby in the conversation.
- If the user corrects the target date (for example, Saturday vs Sunday), treat the correction as ground truth and rebuild the entry from that date only.
- If the user corrects the target date (for example, clarifying Saturday vs Sunday), discard the prior mistaken day summary and rebuild the entry for the corrected date rather than blending adjacent days together.

## Output style

- Keep summaries natural and readable.
- For full journal entries, prefer a raw, personal, natural voice over polished or overly formal writing.
- For quick recaps, list the timeline in order.
- If only one event is known for the day, say that clearly rather than padding with guesses.

## Example

User says: "Just woke up today"
If the platform timestamp is 2026-04-12T16:52:39+00:00 and the user is in Hawaii, summarize as:
- Around 6:52 AM HST, you woke up.

If later asked "What happened today?" and no other same-day events are recorded, answer that so far the day started with waking up around 6:52 AM HST and nothing else has been logged yet.