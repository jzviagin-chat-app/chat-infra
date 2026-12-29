# 0001. Read receipts and clock skew between pods

- **Date:** 2026-12-28
- **Status:** open (left for later; read receipts aren't built yet)

## Question
Messages are ordered by `order_id`, a UUIDv7 made from the clock of the chat pod that received the message
(decided 2026-12-25, `PLAN.md` §5.1). NTP leaves milliseconds of skew between pods. A cumulative read receipt
("read up to `order_id` X") can then mark as read a message the reader never saw. How should read receipts
work?

## Options
- **A per-conversation counter** instead of server time. Pros: exact order. Cons: one LWT per message, slow;
  dropped on 2026-12-25 for that reason.
- **Cassandra `now()`** for the order. Pros: one clock. Cons: only while there is one Cassandra node; with
  more nodes each has its own clock again.
- **Receipts per `msg_id`.** Pros: exact. Cons: one receipt per message.
- **Cumulative "read up to X", sent only once the app has everything before X** (no gap in its inbox
  cursor). Pros: cheap, one receipt for many messages. Cons: still marks a message as read if it reached
  the server after X but sorts before X.

## Decision
None yet. The likely choice is the cumulative "read up to X" sent only once the app has everything before X.

## What drove it
The case needs two messages within milliseconds of each other plus out-of-order delivery: rare, and the harm is
a wrong "read" mark. Related and accepted: the same skew can swap two messages sent milliseconds apart.

## Scenario
A group. Alice's "yes" goes through pod A (clock +5 ms) → `order_id` 12:00:00.105. 1 ms later Carol's "no" goes
through pod B → 12:00:00.101 (earlier). Bob's phone gets "yes" first; Bob opens the chat → "read up to .105".
Then "no" arrives and is sorted above "yes". Carol's app shows "no" as read by Bob, who never saw it.
