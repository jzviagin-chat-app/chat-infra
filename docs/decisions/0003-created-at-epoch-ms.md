# 0003. `created_at` as epoch milliseconds, UTC

- **Date:** 2026-12-28
- **Status:** decided

## Question
How does the app send `created_at` (the moment it created the message, its own clock)?

## Options
- **Epoch milliseconds, UTC, an integer.** Pros: one spelling, no time zones; the app gets it from
  `Date.now()`. Cons: the sender's own time zone isn't kept.
- **ISO 8601 text.** Pros: readable. Cons: many valid spellings (offsets, precision) to parse and check.

## Decision
Epoch milliseconds, UTC, an integer. Outside ±24 h of the server's time → `bad_created_at` (exactly 24 h is
accepted). It is only shown, never used for ordering (`order_id` orders).

## What drove it
One spelling and no time-zone handling on either side. The exact moment is kept; the sender's time zone can
be added later if needed.

## Scenario
A user in Israel sends at 23:30 local time. The app sends `Date.now()`; a recipient abroad shows it in their own
time zone, and the server compares it with its clock without parsing anything.
