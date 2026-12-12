# Chapter 016 - Create and Switch Branches Safely

## Core idea

A branch is a movable pointer to a commit. Create a branch for isolated work and switch to it before editing. Uncommitted changes may prevent switching if files would be overwritten, so inspect and commit or stash first.

## Command examples

~~~sh
git branch
git switch -c feature/summary
git branch --show-current
git switch main
~~~

The exact output depends on repository state. Use **git status** to see the current state and **git diff** to inspect content changes before recording or discarding them.

## Worked explanation

Treat each command as an operation on a specific layer: working files, staging index, local history, or remote refs. The examples show how to inspect the current state, perform the requested action, and verify the outcome.

## Common mistakes

- Running the command from a different repository than intended.
- Confusing staged and unstaged changes.
- Skipping the inspection step before an operation that changes history or files.
- Reusing sample names without checking whether the path exists.

## Exercises - solved

**Question:** Why create a feature branch?

**Answer:** It keeps in-progress work separate from the main line so it can be reviewed and integrated deliberately.

**Check:** Explain which files or history references changed, then confirm with **git status**.

## Terminal coding challenge - solved

**Task:** Create a branch, verify it is current, then return to main without losing work.

**Solution:**

~~~sh
git switch -c feature/summary
git branch --show-current
git switch main
~~~

**Verification:** Inspect the command result and repository status. If the operation affects history, confirm the intended commit or tag with **git log** or **git show**.

## Remember

Keep the change focused, use descriptive messages, and practice recovery commands in a disposable repository first.

## References

- [Git branches](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)
