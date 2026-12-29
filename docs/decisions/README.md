# Decision records

One file per discussion with the owner about the design (decided 2026-12-28): what was asked, which options
there were, what was chosen and why. `PLAN.md` and `ARCHITECTURE.md` say what the system does; these records
keep the reasoning, so a question isn't argued again from scratch later.

**Every discussion gets a record**, also when nothing is decided yet (status `open`). Other repos hand the
record to the chat-infra session, like any other change to these docs. `PLAN.md` links to the records.

## File name
`NNNN-<topic>.md`: the next free four-digit number, then a short topic in lowercase with dashes
(e.g. `0004-message-size-limit.md`). Numbers are never reused; a record that is replaced stays, with status
`replaced by NNNN`.

## Format
```markdown
# NNNN. <Title>

- **Date:** YYYY-MM-DD (the discussion; later changes add their own date)
- **Status:** open | decided | replaced by NNNN

## Question
What had to be decided, and why it came up.

## Options
- **<Option>**: what it is. Pros: … Cons: …

## Decision
What was chosen (or "none yet" for an open record).

## What drove it
The facts and priorities that decided it; costs accepted by the owner, with the date.

## Scenario
An exact example where the decision helps or matters.
```

## Records
| # | Topic | Status |
|---|---|---|
| [0001](0001-read-receipts-clock-skew.md) | Read receipts and clock skew between pods | open (left for later) |
| [0002](0002-payload-base64.md) | `send` `payload` as base64 | decided |
| [0003](0003-created-at-epoch-ms.md) | `created_at` as epoch milliseconds, UTC | decided |
| [0004](0004-message-size-limit.md) | Message size limit (512 KiB of base64, frame 520 KiB) | decided |
| [0005](0005-sender-device-id-in-history.md) | Why `message_history` stores `sender_device_id` | decided |
