# Chapter 039 - Amend the Latest Local Commit

## Core idea

Amend replaces the latest commit with a new commit object. Stage the intended change first. It is appropriate for correcting a local message or adding an omitted file before publishing. If the commit is already shared, coordinate before updating the remote because its ID changes.

## Command examples

~~~sh
git add README.md
git commit --amend --no-edit
git commit --amend -m "Improve setup notes"
git show --stat HEAD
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

**Question:** Does amending keep the old commit ID?

**Answer:** No. It creates a replacement commit with a new ID, even if the message is unchanged.

**Check:** In practice, use a disposable repository and confirm the before-and-after state with **git status** and **git log**.

## Terminal coding challenge - solved

**Task:** Add a missed local file to the latest unpublished commit and inspect the new commit.

**Solution:**

~~~sh
git add notes.md
git commit --amend --no-edit
git show --stat HEAD
~~~

**Verification:** Confirm the intended commit, branch, or removal preview. Do not execute a destructive variant until the preview matches the intended files.

## Remember

When the goal is to undo a published change, prefer a new revert commit. Keep a rescue reference before experimenting with local history.

## References

- [git commit --amend](https://git-scm.com/docs/git-commit)
