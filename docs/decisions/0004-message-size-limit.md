# 0004. Message size limit

- **Date:** 2026-12-28 (cost accepted by the owner 2026-12-29)
- **Status:** decided

## Question
How big may a `send` `payload` be, and what is the gateway's frame limit after `auth`?

## Options
- **512 KiB of base64 text** (524,288 characters, ≈ 384 KiB decoded), checked before decoding; frame limit
  520 KiB. Pros: fits the longest text message under E2E with headroom; checked without decoding. Cons: memory
  per socket (below).
- **512 KiB of decoded bytes** (683 KiB of base64, frame limit 700 KiB). The first build did this by mistake
  (below). Cons: 33% more than intended, more memory per socket.
- **Large content over HTTP uploads** instead of the socket. Pros: no big frames on the socket. Cons: a new
  upload path; planned for media anyway, so it stays the alternative for later.

## Decision
`payload` up to 524,288 base64 characters (512 KiB of text, ≈ 384 KiB decoded), checked before decoding.
Gateway frame limit after `auth`: 520 KiB = 512 KiB of payload + 8 KiB for the other fields (they take ~250 bytes).

## What drove it
- The app's text limit is 65,536 characters, like WhatsApp (third-party sources; Meta doesn't publish it).
- Bytes per character (UTF-8): English 1, Hebrew 2, emoji up to 4 → worst case 256 KiB.
- E2E: ciphertext ≈ plaintext + a small overhead; as base64 +33% → ≈ 341 KiB.
- Limit: ≈ 341 KiB × 1.5 headroom ≈ 512 KiB of base64 text.
- Mistake caught on the way (for the record): the first build counted 512 KiB of decoded bytes (683 KiB of
  base64, frame limit 700 KiB), 33% more than intended; fixed before merge.
- Cost accepted by the owner (2026-12-29): each socket can hold one incoming frame in memory, so ~500 sockets
  sending full frames at once would fill a 256 MiB chat pod. Only an attack reaches it (it needs that many
  signed-in devices, each through SMS); worst case a pod restart. Plus some CPU per abusive client (JSON and
  base64 parsing on the event loop). Revisit before launch.

## Scenario
A user pastes a full 65,536-character message. Under E2E its base64 ciphertext is at most ≈ 341 KiB (all
emoji, the worst case; all Hebrew ≈ 171 KiB): under the 512 KiB limit, so it is sent. A frame of 524,292 base64 characters is refused with
`too_large` before anything is decoded (verified on production 2026-12-29).
