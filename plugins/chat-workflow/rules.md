# Chat system: general rules (from the chat-workflow plugin, chat-infra)

These rules apply in every repo of the chat system. Project and language rules (the repo's `CLAUDE.md`, later
language plugins) add to them; where they are more specific, they win.

## Code
- **Human readable and easy to understand.** A reader understands what the code does, and why, from reading
  it, without running it or guessing. No hacky or "clever" code that works for reasons nobody can see.
  Prefer the plain, obvious way, even when it is a few lines longer.
- **One entry point per kind of change.** Whatever must always go with a change (taking a lock, marking a
  cache dirty, writing a cache, publishing an event) is done by the one function that makes the change,
  never repeated at each call site, where future code could forget it. If a step can still be skipped,
  have a safety net (e.g. a retry loop over dirty rows) and a test that proves the side effects happen.
  Reviewers: a new call site that repeats such steps by hand is a blocker.

## Findings (review and e2e)
Only realistic problems count. Severity:
- **Blocker**: can cause an outage, data loss, a security hole, or wrong or broken behaviour the user sees.
  A blocker sends the work back to the coding agent.
- **Note**: anything else. Reported once, never a reason for another round.
Don't report theoretical edge cases that can't happen in this system, or style preferences beyond the rules.

## Decisions
- **Every design discussion with the owner gets a record** in chat-infra `docs/decisions/` (one file per
  discussion, `NNNN-<topic>.md`, format in its `README.md`), also when nothing is decided yet. Other repos hand
  the record to the chat-infra session, like any other change to the shared docs.

## Workflow
Tasks run with the `/chat-workflow:task` skill: plan with the owner first; nothing is executed until the owner
says so.
