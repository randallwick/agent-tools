---
name: cleanup
description: Perform post-merge Git cleanup when the user invokes $cleanup, selects Cleanup through /skills, or asks to return to the base branch, fast-forward, and delete the merged feature branch. Does not merge PRs or clean working-tree files.
---

# Post-merge cleanup

Invoke with `$cleanup`, select Cleanup through `/skills`, or choose `/cleanup`
where the client exposes skills as slash commands. Codex CLI's `/clean` is a
built-in alias for `/stop`; it is unrelated to this skill.

Invocation authorizes post-merge cleanup for the current task. Restore and
fast-forward the verified base branch in the primary checkout when safe, remove
an eligible worktree created specifically for the merged task, delete the
verified merged local feature branch, and remove its stale remote-tracking ref
if the remote branch is already gone. Delete an existing remote branch only if
the user explicitly requests it. Honor narrower instructions and preserve
unrelated checkouts and worktrees. Do not merge a PR, activate configuration,
restart services, or interact with the desktop as part of cleanup.

## Identify and verify

- Read applicable repository instructions. Identify the repository, current
  branch, local base branch, upstream remote, and worktrees using current Git
  state. Capture the feature branch name before switching.
- Resolve the target PR from an explicit argument, current-task context, or the
  current feature branch. If ambiguous (especially when already on main), ask
  which PR/branch; never guess the latest merged PR or bulk-delete branches.
- Inspect `git status --short --untracked-files=all`. Preserve unrelated files,
  including untracked notes such as `COMFYUI_RESUME.md`. Stop on tracked edits
  that would be carried across the switch. Never stash, reset, commit, discard,
  or run `git clean` to make cleanup possible. Let normal Git checkout checks
  protect untracked-path collisions.
- If task work moved from an original checkout into a task worktree, inspect
  both checkouts before declaring cleanup complete. Trace remaining edits using
  the session history and compare them with the merged PR; distinguish unrelated
  work, unique task work, and leftovers superseded by the merge. Do not assume
  edits are unrelated merely because they remain in the original checkout.
  Preserve them, report superseded leftovers explicitly, and request permission
  to remove them when required. Cleanup invocation alone does not authorize
  discarding working-tree files. Continue independent safe cleanup when one
  checkout must remain unchanged.
- Verify the PR is actually merged through the hosting service (for GitHub,
  `gh pr view` can return state, base/head refs, head OID, merge commit, and repo).
  A closed/unmerged PR or an unverifiable merge is not deletion evidence.
- Fetch the relevant remote without broad pruning. Verify the merge commit is
  an ancestor of the fetched base. The local base must have no commits absent
  from its remote base; stop on local-only commits or divergence.
- If the local feature branch exists, verify its tip equals the merged PR's
  head OID and identify any checkout using it. Preserve branches with additional
  commits. Check that the feature branch is free immediately before deleting it.
  Respect non-main bases and remotes; use main only when it is the actual base.

## Restore the base and retire the task worktree

**Restore the base in the primary checkout.** Identify the primary checkout and
the checkout holding the actual base branch with `git worktree list --porcelain`.
Inspect the primary checkout and task worktree before making changes. If the
base is already in the primary checkout, fast-forward it there with
`git merge --ff-only <remote>/<base>` when safe. If the primary checkout is on
the verified merged task branch or is clean and detached at a commit reachable
from the fetched base, switch it normally to the base and fast-forward it,
provided the switch preserves local files and the checkout is available for
this task. If the task worktree already holds the base, apply the retirement
checks below first, then retry restoration once the base is free. Preserve a
primary checkout on an unrelated branch, with unrelated work, or in use by
another task. Report why restoration is pending. Do not switch the task
worktree to the base as a fallback.

**Retire the task worktree.** Remove a linked worktree only after verifying that
it was created specifically for the merged task, that its current commit is the
verified merged feature tip or is reachable from the fetched base, and that it
contains no remaining work to preserve. Check tracked changes, untracked and
ignored files, nested worktrees, and any evidence of active use by another
session or process. Run `git worktree remove <exact-path>` from outside that
worktree, without `--force`. If a check is inconclusive or removal fails,
preserve the worktree and report the reason. If an idle, clean task worktree
already holds the base and is safe to switch, detach it at its current commit
to release the branch. If it cannot safely be switched or removed, report where
the base is held and leave base restoration pending.

## Delete the verified feature refs

**Delete the verified feature branch.** Continue with the local and remote ref
deletion rules below once the feature branch is free. If a preserved worktree
still holds it, leave the local branch in place and report that deletion is
pending. Continue any independent cleanup that remains safe.

1. Delete the feature with `git branch -d`. Squash/rebase merges can make Git
   reject ancestry-based deletion. `git branch -D` is acceptable only after
   confirming the exact local tip is the merged PR head and the fetched base
   contains that PR's merge commit. Explain that evidence briefly if needed.
2. Check the exact remote feature ref with `git ls-remote --heads`. Distinguish
   an absent ref from a failed remote query. If the remote branch still exists,
   preserve it unless remote-branch deletion was explicitly requested. If
   requested, delete it only when it belongs to this repository/task and still
   equals the verified PR head. Use an exact ref and an explicit expected-OID lease to
   protect against concurrent pushes; preserve a changed branch and report it.
   Do not delete a fork's branch unless explicitly requested.
3. If GitHub already deleted the remote branch, skip remote deletion. Remove
   only its stale remote-tracking ref if present. Do not retry a missing-ref
   deletion or prune unrelated refs. Skip any already-completed cleanup step.

## Verify and report

Check the final branch, local/remote base OIDs or ahead/behind counts, the exact
feature refs, and working-tree status. State the base commit and what was
removed, already absent, or preserved. If both an original checkout and a task
worktree were involved, report each checkout's final branch and working-tree
status, including any superseded leftovers awaiting removal approval. Call a
working tree clean only if it actually is; mention preserved changes/untracked
files. Keep the result brief.

Verify the primary checkout’s branch and status, the checkout holding the base
branch and its commit relative to the fetched remote base, the removal or
preservation of the exact task worktree, and the final feature refs. Report any
pending step with the specific condition that prevented it. A task worktree
holding the base does not satisfy primary checkout restoration.
