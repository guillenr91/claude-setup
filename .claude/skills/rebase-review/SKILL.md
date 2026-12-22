---
name: rebase-review
description: >-
  Fetch the latest base branch, optionally squash a working branch, rebase it, resolve conflicts, and review integration. Invoke when the user explicitly requests this workflow or calls /rebase-review. Do not invoke for ordinary reviews or fetches.
---

# Rebase Review Skill

Apply the global `# Context` brevity and formatting rules to this file.

Rebase the working branch onto the current base and independently review the resulting changes.

1. Inspect the current branch, worktree, staged and untracked changes, active Git operations, remotes, upstream, and PR base when available. Identify the base branch and its remote from the user's instruction or verified PR configuration; ask if ambiguous. Do not rebase a detached HEAD or the base branch itself. Preserve uncommitted work; if it prevents a safe rebase, explain options and ask before changing or stashing it.
2. Fetch the selected base branch from its remote. Verify the fetched remote-tracking commit and identify the branch's divergence point and commits unique to the working branch. Record the original branch tip, base commit, and commit list for recovery and comparison. Do not alter unrelated refs or push.
3. If more than three commits are unique to the working branch, offer to squash them into one to three coherent, independently meaningful commits before rebasing. Show the proposed grouping and complete, descriptive commit messages; apply `commit-review` conventions and approval requirements. Wait for the user's selection and explicit approval of the exact grouping and messages. If declined, rebase all existing commits. Preserve the combined changes, authorship where appropriate, and a recoverable reference to the original tip. Never squash silently.
4. Rebase the working branch onto the fetched base commit. Resolve conflicts by reading both sides, their surrounding code, and applicable requirements; preserve intended behavior and base-branch changes. Continue until complete. If intent or a safe resolution cannot be established, explain the conflict and evidence, request the missing decision, and leave the rebase recoverable. Do not discard changes or bypass hooks to force completion.
5. Compare the rebased branch with the fetched base and original branch changes, including conflict resolutions. Plan and run meaningful checks for affected behavior and report any blocked checks. Invoke `code-review-rigor` and follow the global `# Engineering standards` requirement for a new clean-context review agent. Review the entire branch delta against the fetched base in detail, including design integration, behavior, and reuse of existing base-branch code; identify duplication and simpler reuse opportunities as candidates and validate findings under that skill. Follow its triage and operator-decision requirements before applying review fixes.
6. Report the base commit, resulting branch tip, commit count and any approved squash, conflict resolutions, checks and results, and review outcome or outstanding blockers. Do not push; apply the global `# Shared-surface publishing` rule to any later push.
