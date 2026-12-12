# Chapter 008 - Record Clear Commits

## Core idea

A commit saves the staged snapshot with a message and metadata. Prefer focused commits that describe one logical change. The message subject should state what changed; details can go in a body when needed.

## Command examples

~~~sh
git diff --cached
git commit -m "Document setup steps"
git show --stat --oneline HEAD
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

**Question:** Will an unstaged change be included in an ordinary commit?

**Answer:** No. Only staged content is recorded.

**Check:** Explain which files or history references changed, then confirm with **git status**.

## Terminal coding challenge - solved

**Task:** Review a staged patch, commit it, and verify the resulting snapshot.

**Solution:**

~~~sh
git diff --cached
git commit -m "Add setup documentation"
git show --stat --oneline HEAD
~~~

**Verification:** Inspect the command result and repository status. If the operation affects history, confirm the intended commit or tag with **git log** or **git show**.

## Remember

Keep the change focused, use descriptive messages, and practice recovery commands in a disposable repository first.

## References

- [git commit](https://git-scm.com/docs/git-commit)
