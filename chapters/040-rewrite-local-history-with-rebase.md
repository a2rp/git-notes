# Chapter 040 - Rebase Commits onto a New Base

## Core idea

Rebase replays commits on a new base, creating new commit IDs. It can produce a linear history and update a feature branch with main. Resolve conflicts one commit at a time, then continue; abort returns to the pre-rebase state. Avoid rebasing commits that others already use unless coordinated.

## Command examples

~~~sh
git fetch origin
git switch feature/report
git rebase origin/main
git rebase --continue
git rebase --abort
~~~

The exact output depends on repository state. Use **git status** and **git diff** before commands that move references, overwrite files, or remove untracked content.

## Worked explanation

The examples distinguish inspection from mutation. First identify the target commit and the current state. Then choose the least destructive command that solves the task. Verify the resulting branch, index, working tree, and history.

## Common mistakes

- Running a destructive command before previewing its target.
- Assuming local and remote branch pointers move together.
- Rewriting a commit that collaborators already depend on.
- Treating a reflog as permanent or shared backup storage.

## Exercises - solved

**Question:** Why should shared commits not be rebased casually?

**Answer:** Their IDs change, so collaborators may have based work on the old history and need coordinated recovery.

**Check:** In practice, use a disposable repository and confirm the before-and-after state with **git status** and **git log**.

## Terminal coding challenge - solved

**Task:** Rebase a private feature branch onto the latest main and inspect its log.

**Solution:**

~~~sh
git fetch origin
git switch feature/report
git rebase origin/main
git log --oneline --graph -8
~~~

**Verification:** Confirm the intended commit, branch, or removal preview. Do not execute a destructive variant until the preview matches the intended files.

## Remember

When the goal is to undo a published change, prefer a new revert commit. Keep a rescue reference before experimenting with local history.

## References

- [git rebase](https://git-scm.com/docs/git-rebase)
