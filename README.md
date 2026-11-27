# Agent Tools

Reusable skills for coding agents.

## Contents

- [Adversarial Research Loop](#adversarial-research-loop)
- [Adversarial Review Loop](#adversarial-review-loop)
- [Cleanup](#cleanup)
- [Wrap Up](#wrap-up)

## Adversarial Research Loop

Breaks difficult research into claims, checks them against primary sources, and uses independent review to surface disputed or weakly supported findings.

[Read the research skill](skills/adversarial-research-loop/SKILL.md).

## Adversarial Review Loop

Reviews plans, handoffs, prompts, and PR summaries before they are used or dispatched. Reviewers identify concrete issues and check the revised artifact before it proceeds.

[Read the review skill](skills/adversarial-review-loop/SKILL.md).

## Cleanup

Restores and fast-forwards the base checkout after a merge, then removes the task worktree and feature refs once their safety checks pass.

[Read the cleanup skill](skills/cleanup/SKILL.md).

## Wrap Up

Finishes the remaining PR, activation, merge, and cleanup steps for the current task. It reuses an existing PR and skips activation when it has already been verified.

[Read the wrap-up skill](skills/wrap-up/SKILL.md).
