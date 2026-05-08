---
name: hermes-gateway-message-timestamp-debugging
description: Trace real platform message timestamps through Hermes gateway adapters and identify where they are replaced or dropped before journaling/transcript persistence.
version: 1.0.0
author: Hermes
license: MIT
---

# Hermes gateway message timestamp debugging

Use this when a user expects journal entries or recalls to use the actual message send time from Telegram or another gateway platform, but Hermes appears to use vague timing or processing-time timestamps instead.

## When to use

- User says message times should come from the platform send time
- Telegram/Discord/etc. clearly has a native sent timestamp but Hermes recall/journaling does not reflect it
- You need to verify whether the adapter, gateway runner, or transcript persistence is dropping/replacing timestamps

## Fast investigation workflow

1. Inspect the normalized gateway event model.
   - Look for `class MessageEvent` in `gateway/platforms/base.py`.
   - Confirm there is a `timestamp` field and note its default.

2. Inspect the platform adapter that constructs the event.
   - For Telegram, search `gateway/platforms/telegram.py` for `MessageEvent(`.
   - Verify whether `timestamp=message.date` is passed through.

3. Inspect the gateway runner/transcript path.
   - Search `gateway/run.py` for where user/assistant transcript entries are persisted.
   - Look for local `datetime.now()` usage and whether it is used instead of `event.timestamp`.

4. Compare the two layers.
   - If the adapter sets the real platform timestamp but transcript/journal persistence writes `datetime.now()`, the bug is downstream of the adapter.

5. Explain the finding precisely.
   - Say: the platform provides the real sent time, but Hermes is not consistently plumbing that timestamp through to transcript/journal persistence.
   - Avoid blaming the platform when the bug is in Hermes.

## Known code landmarks

### Normalized event model

`gateway/platforms/base.py`
- `MessageEvent.timestamp: datetime = field(default_factory=datetime.now)`

### Telegram adapter sets real message time

`gateway/platforms/telegram.py`
- In the `MessageEvent(...)` construction path, Telegram currently passes:
  - `timestamp=message.date`

This means Telegram already provides the real sent timestamp to Hermes.

### Gateway persistence currently overwrites timing context

`gateway/run.py`
- In the persistence path around transcript writes, the runner sets:
  - `ts = datetime.now().isoformat()`
- That `ts` is then attached to transcript entries, including user messages.

Practical implication:
- Journaling/recall that depends on persisted transcript timestamps may reflect processing time, not the original platform send time.

## Recommended fix direction

1. Preserve `event.timestamp` in the gateway runner.
2. Use `event.timestamp.isoformat()` for the user-message transcript timestamp when available.
3. Keep `datetime.now()` only as a fallback if the platform event lacks a timestamp.
4. Also inject the inbound timestamp into the agent-visible user text when the product behavior depends on the model explicitly seeing message time (for example journaling by send time). A practical pattern is a prefixed note like:
   - `[User message timestamp: 2026-04-10T15:15:00-10:00]`
5. Preserve timestamps when the message is rewrapped or queued internally, such as `/queue` or adapter pending-message flows.
6. Audit any journaling or transcript summarization code that reads persisted timestamps to ensure it uses the preserved event timestamp.

## Implementation notes that worked

In `gateway/run.py`, a reliable approach was:
- add a helper that returns a stable ISO timestamp from `event.timestamp` with `datetime.now()` only as fallback
- add a helper that prepends the inbound timestamp note to the user-visible text passed to the agent
- use the inbound timestamp for persisted `role=user` transcript entries
- keep response/assistant entries on processing time (`datetime.now()`) so reply timing still reflects when Hermes answered

This preserves both:
- true user send time for journaling/recall
- true assistant response time for transcript/debugging

### Internal queueing pitfall

If gateway code creates a new `MessageEvent(...)` while an agent is already running (for example `/queue <prompt>`), explicitly copy `timestamp=event.timestamp`. Otherwise the new event silently falls back to `MessageEvent.timestamp`'s default `datetime.now`, reintroducing the bug.

### Sentinel/staleness pitfall discovered during testing

While verifying timestamp fixes, a regression appeared in gateway race-guard tests: the stale-agent eviction logic treated `_AGENT_PENDING_SENTINEL` as infinitely idle and evicted it immediately. That broke `/stop` and message queueing during startup.

Practical fix:
- when evaluating stale eviction in `gateway/run.py`, do not use the inactivity-based eviction path for `_AGENT_PENDING_SENTINEL`
- only evict the sentinel on the extreme wall-clock fallback, not because it lacks activity metadata

Without this guard, unrelated timestamp changes can surface flaky concurrency failures in session startup tests.

## Minimal verification checklist

- Send a Telegram message with a known visible time
- Confirm adapter still builds `MessageEvent(timestamp=message.date)`
- Confirm the agent-visible user text includes the inbound timestamp note when journaling behavior depends on it
- Confirm persisted transcript `role=user` entry uses the inbound timestamp, not processing time
- Confirm assistant/transcript response entries still use response-time timestamps
- Re-test journal recall to ensure exact times line up with sent-message time
- Run race/queue gateway tests as well, because sentinel handling can regress while changing this code path

## Regression tests worth adding

Add focused gateway tests that verify:
- `_handle_message_with_agent()` passes a user message containing the expected inbound timestamp note to `_run_agent`
- transcript fallback persistence uses the inbound timestamp for the user entry
- assistant fallback persistence does not reuse the user timestamp
- existing race-guard tests still pass after the change

## Important finding saved from prior debugging

A user suspected Telegram itself was not providing timestamps. Investigation showed that was false: Telegram timestamps are already available in Hermes via `message.date`. The real issue was downstream persistence in `gateway/run.py`, where `datetime.now()` was being used for transcript entries instead of the message event timestamp. A complete fix also needed the model to see the inbound timestamp in the user text and required preserving timestamps through internal queueing paths.