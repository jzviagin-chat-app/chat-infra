# 0005. Why `message_history` stores `sender_device_id`

- **Date:** 2026-12-29
- **Status:** decided (not needed today)

## Question
`message_history` rows carry `sender_device_id` next to the sender's `user_id`. Nothing reads it today: why
store it?

## Options
- **Store it.** Pros: below. Cons: 16 bytes per row.
- **Store only the sender's `user_id`.** Pros: 16 bytes less per row. Cons: the information can't be added to
  rows already written.

## Decision
Store it.

## What drove it
- **E2E (the main reason):** in Signal-style E2E each device has its own keys and sessions. To decrypt a
  message from history, the recipient's app must know which of the sender's devices encrypted it. Without it,
  history couldn't be decrypted later.
- **Restoring the sender's own messages:** a device syncing from history (a new device, or after its inbox
  expired) can tell "sent from this device" (matched against its outbox, so a retried optimistic send isn't
  shown twice) from "sent from my other device".
- **Delivery ✓✓ later:** receipts go back to the device that sent the message (the inbox rows carry
  `sender_device_id` for the same reason).
- Cost: 16 bytes per row.

## Scenario
E2E is live. Alice writes from her linked tablet; Bob's phone expires its inbox and syncs the conversation from
history. Each row names the tablet as the sending device, so Bob's app picks the session with the tablet's keys
and decrypts the message.
