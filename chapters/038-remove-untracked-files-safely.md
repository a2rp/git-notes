# Chapter 038 - Clean Untracked Files Safely

## Core idea

git clean removes untracked files that are not protected by ignore rules. Start with a dry run. The -d option includes untracked directories; -x also includes ignored files and can remove build outputs or local data. This operation does not create a commit and deleted files may be unrecoverable.

## Command examples

~~~sh
git clean -n
git clean -nd
git clean -i
git clean -fd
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

**Question:** What should happen before running git clean -fd?

**Answer:** Run a dry run such as git clean -nd and inspect every listed path.

**Check:** In practice, use a disposable repository and confirm the before-and-after state with **git status** and **git log**.

## Terminal coding challenge - solved

**Task:** Preview untracked files and directories that would be deleted without deleting them.

**Solution:**

~~~sh
git clean -nd
~~~

**Verification:** Confirm the intended commit, branch, or removal preview. Do not execute a destructive variant until the preview matches the intended files.

## Remember

When the goal is to undo a published change, prefer a new revert commit. Keep a rescue reference before experimenting with local history.

## References

- [git clean](https://git-scm.com/docs/git-clean)
