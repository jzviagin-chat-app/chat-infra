# 0002. `send` `payload` as base64

- **Date:** 2026-12-28
- **Status:** decided

## Question
How does the opaque message `payload` travel in the JSON `send` frame (and later `deliver`)?

## Options
- **A standard padded base64 string.** Pros: carries any bytes, so binary E2E ciphertext later fits without a
  contract change. Cons: +33% size in the frame; the server decodes it (CPU).
- **A plain JSON string.** Pros: no size overhead for text; readable. Cons: can't carry binary ciphertext.

## Decision
A standard padded base64 string. An empty payload is accepted. The size limit counts the base64 text and is
checked before decoding (0004).

## What drove it
The payload becomes binary E2E ciphertext later; changing its encoding then would be a breaking change for
every app. The +33% is accepted.

## Scenario
E2E arrives: the app encrypts the message into raw bytes and base64-encodes them into the same `payload` field.
The server, the tables and the frames don't change; only `payload_ver` tells the apps how to read it.
