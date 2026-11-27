---
name: wrap-up
description: Finish the current task through PR, activation, merge, and post-merge Git cleanup when the user requests wrap-up. Reuse an existing PR, skip an already verified activation, and resume from the first unfinished step.
---

# Wrap up the current task

A request to run `$wrap-up` authorizes the remaining PR, activation, merge and
cleanup steps for the current task and its identifiable activation target.
That includes restoring the verified base branch in the primary checkout and
removing a worktree created specifically for the merged task when it passes the
cleanup skill’s removal checks. Honor any narrower user instructions. Invoking
this skill constitutes express permission for the applicable activation.
Proceed without requesting each approval again.
This covers the task changes present at invocation and their resulting commits
and build artifacts; committing those same changes does not require another
activation approval. Substantive later changes follow the revision rules below.
Proceed without requesting each approval again. Honor narrower instructions such
as “no activation,” “PR only,” or “do not merge.” Merely discussing or creating
this skill does not invoke it or authorize repository/deployment changes.

Keep authorization tied to the current task's change set and target. Read the
repository instructions and use its established build, activation and merge
workflow. If the intended change set, PR or activation target is ambiguous,
clarify that point before dependent mutations; continue independent preparation.
Do not expand activation to unrelated committed work, another host, production
deployment or newly proposed fixes. Explain lifecycle effects before switching.
Separate desktop interactions, model inference, downloads and other live tests
still require their own authorization where repository instructions require it.
If approval review blocks an action, report the action and stated reason; finish
unaffected work and request the missing permission rather than bypassing it.

## Establish which steps remain

Use current evidence, not the existence of a feature branch or a clean checkout.
Identify the repository, task changes, feature branch, actual base, upstream
remote, worktrees, PR/head OID and applicable activation target. Capture the
feature name before switching. Inspect `git status --short --untracked-files=all`
and preserve unrelated tracked and untracked work.

Consult the hosting service for the task's PR, including merged PRs if necessary.
Use the explicit PR, session context or exact feature branch; never infer the
task from the latest merged PR. Record each stage as pending, verified complete,
not applicable or blocked, with the evidence that supports that decision.

- **PR:** Reuse an existing open PR and its branch. A merged PR is complete; do
  not create another PR for the same changes. A closed, unmerged PR is not
  completed; resolve the reason before reopening or replacing it. If wrapping
  up after cleanup, use known task/PR context even when already on the base.
- **Activation:** Skip when the task's current effective configuration is
  demonstrably deployed on the intended target. Check live state even when the
  session records a successful activation: a later rollback or revision may
  invalidate it. A build, clean worktree, merge or earlier revision's activation
  is not sufficient. If the task has no applicable activation, mark it not
  applicable rather than inventing a deployment.
- **Merge:** Skip only when the hosting service confirms the exact task PR is
  merged. Verify its merge commit reaches the fetched base before cleanup.
- **Cleanup:** Skip steps already completed; never recreate a deleted feature
  branch just to delete it again.

## PR, when needed

Finish required validation for the scoped changes. Reuse the current task's
single feature branch and PR unless instructed otherwise; if a branch is needed,
use the repository's purpose-based naming convention. Stage and commit only the
known task files or hunks, inspecting the actual staged diff. Do not sweep in
unrelated files, split the session into stacked PRs or force-push to make progress.

Push the scoped branch and create a PR only if none already exists. Update an
existing open PR only when its changes or description need updating. Describe
actual final behavior, validation, activation state and material limitations.
Record the exact head OID that will be validated, activated and merged.

## Activation, when needed

Build/evaluate the intended configuration and run its required checks before
activation. Compare the built artifact with the deployed baseline, including
service launch commands, generated catalogs and managed client settings when
relevant. Resolve unexpected additions, removals or lifecycle changes before
switching. If HEAD contains unrelated undeployed changes, preserve them and use
an established focused deployment method, or obtain approval for the broader
scope. Do not silently activate all of HEAD.

For NixOS, verify `/run/current-system`, the persistent system profile and the
built toplevel. For Home Manager or nix-darwin, use their deployed-generation and
activation records and inspect the affected live settings/services. A recorded
successful activation of the same artifact, still selected live and persistently,
is evidence to skip. If artifact hashes differ, prove effective configuration
equivalence before skipping; branch renames and squash merges alone do not
justify another switch. Do not ignore substantive differences as metadata.

Announce the affected target, services and lifecycle effects, then perform the
already-authorized activation using the repository's established command.
Invocation does not authorize killing an unrelated active job to make a switch
succeed. Respect active-work and desktop permission boundaries. Stop on a failed
or unverified activation rather than merging an unfinished rollout; report the
failure and complete only independent safe work.

After switching, verify the deployed artifact/source, persistent selection,
service health and relevant passive catalog/settings checks. Report live tests
separately from builds or fixtures. Do not load models or open test windows just
to declare activation verified. Preserve the working rollback generation.

If legitimate changes after invocation alter the approved effective deployment,
reassess scope and validation; obtain renewed authorization where the repository
requires approval for that revised activation. Never repeat a successful switch
solely because the next workflow stage is merge or cleanup.

## Merge, when needed

Confirm the task PR's current head equals the validated head and required checks
have passed; follow the repository's merge method and branch protection. For
GitHub, guard the merge with `--match-head-commit <verified-head-oid>` and use the
established merge strategy. Do not override failed checks or bypass protection.
If the PR head changes, inspect the delta and repeat the affected validation and
activation decision before merging; never merge an unreviewed replacement head.

Keep remote branch deletion out of the merge command unless separately requested.
Confirm the hosting service reports merged and capture its merge commit.

## Cleanup, after verified merge

Follow the sibling [cleanup skill](../cleanup/SKILL.md) after verifying the
merge. Identify the primary checkout and any worktree created for the task.
Use the primary checkout for the verified base branch when the cleanup skill’s
checks permit it. If the primary checkout is occupied by unrelated work,
preserve it and report that base restoration is pending. Do not check out the
base in the task worktree as a fallback.

If the cleanup skill is unavailable, report that the cleanup stage is pending
and identify any independent steps already completed. Before reporting wrap-up
complete, verify which checkout holds the base branch, whether it matches the
fetched remote base, whether the task worktree was removed or preserved, and
which feature refs remain. Include the PR link, merge commit, and whether
activation ran or was skipped and why.
