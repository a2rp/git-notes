# Chapter 019 - Keep a Clean and Safe History

## Core idea

Use focused commits, descriptive messages, ignore generated files, review staged diffs, and avoid committing secrets. Prefer revert for published changes. Coordinate before rewriting shared history. Keep branches short-lived and delete merged branches when appropriate.

## Command examples

~~~sh
git status --short
git diff --check
git diff --cached
git log --oneline --decorate -10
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

**Question:** What should you do if a secret was committed?

**Answer:** Revoke or rotate the exposed credential immediately, remove it from current files, and follow the repository incident process; deleting the latest file alone does not erase history.

**Check:** Explain which files or history references changed, then confirm with **git status**.

## Terminal coding challenge - solved

**Task:** Review a proposed commit for whitespace issues and accidentally staged files before publishing.

**Solution:**

~~~sh
git diff --check
git diff --cached
git status --short
~~~

**Verification:** Inspect the command result and repository status. If the operation affects history, confirm the intended commit or tag with **git log** or **git show**.

## Remember

Keep the change focused, use descriptive messages, and practice recovery commands in a disposable repository first.

## References

- [Pro Git book](https://git-scm.com/book/en/v2)
