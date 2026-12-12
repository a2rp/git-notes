# Chapter 037 - Understand Reset Modes

## Core idea

Reset moves the current branch reference and can also update the index and working tree. Soft keeps staged content, mixed keeps working files but resets the index, and hard overwrites tracked files to match the target. Inspect status and save important work before resetting.

## Command examples

~~~sh
git reset --soft HEAD
1
git reset --mixed HEAD
1
git reset --hard COMMIT_ID
git status --short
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

**Question:** Which reset mode keeps working-tree edits but unstages them?

**Answer:** Mixed reset, which is the default mode.

**Check:** In practice, use a disposable repository and confirm the before-and-after state with **git status** and **git log**.

## Terminal coding challenge - solved

**Task:** In a disposable repository, unstage changes without deleting the file edits.

**Solution:**

~~~sh
git status --short
git reset --mixed HEAD
1
git status --short
~~~

**Verification:** Confirm the intended commit, branch, or removal preview. Do not execute a destructive variant until the preview matches the intended files.

## Remember

When the goal is to undo a published change, prefer a new revert commit. Keep a rescue reference before experimenting with local history.

## References

- [git reset](https://git-scm.com/docs/git-reset)
