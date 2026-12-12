# Chapter 011 - Save Temporary Work with Stash

## Core idea

A stash saves selected uncommitted changes away from the working tree so you can switch tasks. By default untracked files are excluded; use -u to include them. Apply keeps the stash entry, while pop applies and then removes it if successful.

## Command examples

~~~sh
git stash push -u -m "Pause search work"
git stash list
git stash show -p stash@{0}
git stash apply stash@{0}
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

**Question:** How can you apply a stash but keep it in the stash list?

**Answer:** Use git stash apply instead of git stash pop.

**Check:** Explain which files or history references changed, then confirm with **git status**.

## Terminal coding challenge - solved

**Task:** Save tracked and untracked work with a message, return it later, and verify the changes.

**Solution:**

~~~sh
git stash push -u -m "Pause task"
git stash list
git stash apply stash@{0}
git status --short
~~~

**Verification:** Inspect the command result and repository status. If the operation affects history, confirm the intended commit or tag with **git log** or **git show**.

## Remember

Keep the change focused, use descriptive messages, and practice recovery commands in a disposable repository first.

## References

- [git stash](https://git-scm.com/docs/git-stash)
