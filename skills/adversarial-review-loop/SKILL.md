---
name: adversarial-review-loop
description: Use when the user says "review loop", asks for adversarial review, or asks to validate a handoff, plan, PR summary, research prompt, or agent delegation artifact before dispatch or execution. Enforces a strict reviewer gate that assumes the artifact is flawed, iterates until approval is genuinely hard to withhold, then presents the reviewed artifact for user approval before any worker or researcher is dispatched.
---

# Adversarial Review Loop

Use this skill to gate an artifact before handing it to another agent, using it to execute work, or presenting it as ready. Treat "review loop" as a request for this exact process unless the user explicitly overrides it.

## Core Rule

Do not use friendly approval as evidence. Require an adversarial review that tries to reject the artifact. Approval is valid only when rejection would be unreasonable.

## Workflow

1. Draft the artifact in the main thread.
   - Include concrete context, constraints, non-goals, and required output shape.
   - Separate local facts from assumptions.
   - Include exact commands, errors, file paths, versions, and branch state when relevant.

2. Spawn an adversarial reviewer subagent.
   - Tell the reviewer not to solve the underlying task.
   - Tell the reviewer to assume the artifact is flawed.
   - Ask it to find ambiguities, missing evidence, unsafe assumptions, hidden decisions, premature fixes, and scope drift.
   - Require one of two verdicts: `APPROVE_ENTHUSIASTICALLY` or `REVISE`.

3. Require structured reviewer output.
   - Preserved constraints.
   - Local facts and evidence that anchor the artifact.
   - Remaining ambiguous decisions.
   - Likely ways an implementer, researcher, or worker could still make the wrong move.
   - Required edits when the verdict is `REVISE`.

4. Iterate on `REVISE`.
   - Revise the artifact in the main thread.
   - Send the revised artifact back through adversarial review.
   - Repeat until the reviewer returns `APPROVE_ENTHUSIASTICALLY`.

5. Use a second reviewer for high-risk work.
   - Reviewer A: clarity, completeness, and handoff usability.
   - Reviewer B: safety, scope drift, premature fixes, and preservation of user constraints.
   - Require both reviewers to approve before presenting the artifact.

6. Present the reviewed artifact to the user.
   - State that it passed adversarial review.
   - Show the artifact text that will be dispatched.
   - Do not dispatch the researcher, worker, or implementer until the user approves.

## Reviewer Prompt Template

```text
You are adversarially reviewing an artifact before it is used. Do not solve the underlying task.

Assume this artifact is flawed. Find every ambiguity, missing source, unsafe inference, hidden implementation decision, premature fix, and scope-drift risk.

Return exactly one verdict:
- APPROVE_ENTHUSIASTICALLY: only if rejection would be unreasonable.
- REVISE: if any material issue remains.

Include:
- preserved constraints
- local facts/evidence anchoring the artifact
- ambiguous or unresolved decisions
- likely ways the next agent could make the wrong move
- required edits if verdict is REVISE
```

## Defaults

- For ordinary artifact reviews, use one adversarial reviewer.
- For high-risk work involving production systems, destructive actions, security, auth, money, live infrastructure, or strong user preferences, use two reviewers with distinct focus areas.
- If subagents are unavailable, perform the same adversarial checklist in the main thread and clearly state that no independent reviewer was available.
- Never treat a review pass as permission to mutate files, push branches, deploy, or dispatch a worker when the user has asked to approve first.
