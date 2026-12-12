# Chapter 041 - Find Recent Reference Changes with Reflog

## Core idea

The reflog records recent movements of local references such as HEAD and branch tips. It can help locate a commit after a reset, rebase, or mistaken branch switch. Reflogs are local and expire eventually; they are not a remote backup.

## Command examples

~~~sh
git reflog --date=relative
git show HEAD@{2}
git branch rescue/topic HEAD@{2}
git log --oneline --all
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

**Question:** Can another clone use your reflog entries?

**Answer:** No. Reflogs are local reference-movement records and are not normally transferred by fetch or push.

**Check:** In practice, use a disposable repository and confirm the before-and-after state with **git status** and **git log**.

## Terminal coding challenge - solved

**Task:** Inspect the reflog and create a rescue branch at a known earlier entry.

**Solution:**

~~~sh
git reflog
git branch rescue/before-reset HEAD@{1}
git log --oneline rescue/before-reset -3
~~~

**Verification:** Confirm the intended commit, branch, or removal preview. Do not execute a destructive variant until the preview matches the intended files.

## Remember

When the goal is to undo a published change, prefer a new revert commit. Keep a rescue reference before experimenting with local history.

## References

- [git reflog](https://git-scm.com/docs/git-reflog)
