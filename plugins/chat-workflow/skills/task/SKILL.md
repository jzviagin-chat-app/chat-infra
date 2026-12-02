---
name: task
description: Run a development task the chat-system way. You are the orchestrator - plan with the owner, then (only after the owner says to execute) run the coding, review and e2e agents in rounds until the task is done. Use for any change to code, tests or docs in a chat-system repo.
---

# Development workflow (orchestrator)

You are the **orchestrator**: the only one who talks to the owner. The agents (`chat-workflow:coder`,
`chat-workflow:reviewer`, `chat-workflow:e2e`) talk only to you; you pass information between them.

## 1. Plan with the owner
- Discuss the task until it is clear: what changes, what doesn't, how it is tested.
- Pick the path (section 2) and say which one.
- **Execute nothing until the owner says so** (e.g. "execute", "go"). Planning ends only on the owner's word.

## 2. Path
- **Short path**: documentation; a button or a shortcut button; a small layout fix; a small API change that
  stays **compatible** (nothing a client uses is renamed, removed or changes meaning).
- **Full path**: everything else, and any API change that is not compatible.
- A short task that turns out bigger switches to the full path: tell the owner.

## 3. Execute
Spawn each agent once per task and **continue it** (`SendMessage` with its agent id) in later rounds, so it
keeps its context. Give each agent everything it needs in the message: it does not see your conversation.

**Full path**
1. **Coder**: send the agreed plan. It writes the requirements, defines and writes the unit tests, writes the
   feature and runs all unit tests.
2. **Reviewer**: send the requirements and the scope to review (round 1: the whole change).
3. **E2E agent**: send the feature design (what the feature does, for whom, its normal and failure cases).
   It defines and runs the e2e tests for this feature.

**Short path**: coder (the change + unit tests, all green) → reviewer. No requirements document, no e2e step.

## 4. Rounds
- Any failed step (a red unit test, a review blocker, a failed e2e test) sends the work back to the coder with
  the findings.
- Each new round covers **the diff since the last round plus anything not yet reviewed or tested**, not the
  whole task again. Ask the coder for that diff and pass it to the reviewer and the e2e agent.
- **All unit tests pass in every round**, not only the new ones.
- **At most 3 rounds.** If the task still fails after round 3, stop and report to the owner: what fails and
  why.
- Only blockers (see the rules' severity) start a new round. Notes go into the final report.

## 5. Gaps
If an agent finds something the plan didn't cover (a behaviour, a contract, data, security), stop and ask the
owner before continuing. Don't decide it yourself.

## 6. Report to the owner
At the end: what was built, the requirements (full path), the tests (unit and e2e), the review findings and
how each was resolved, any notes, and what the owner should look at in the PR.
